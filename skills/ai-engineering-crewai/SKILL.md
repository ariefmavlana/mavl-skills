---
name: ai-engineering-crewai
description: Gunakan skill ini untuk membangun sistem multi-agent dengan CrewAI — mendefinisikan Agent/Task/Crew, membangun Flow event-driven, memilih antara Crew vs Flow, integrasi tool/MCP, memory/state persistence, atau deployment agent ke production.
---

# 🤖 *AI Engineering* — *CrewAI* & *Agentic Workflows*

## 📅 Versi Acuan (diverifikasi dari PyPI, Desember 2026)

-   **crewai:** `1.15.47`, Python `>=3.10,<3.14`. **Proyek CrewAI memakai Python 3.13** (belum mendukung 3.14 yang direkomendasikan di skill `python-django-fastapi`).
-   **agentops:** `0.4.21`
-   Model Claude terbaru: lihat skill bawaan `claude-api`; jangan menebak ID model.

## 📁 Struktur Folder

```
src/<project>/
  main.py                 ← entry Flow
  flows/<nama>_flow.py
  crews/<nama>_crew/
    config/agents.yaml  config/tasks.yaml
    <nama>_crew.py
  tools/                  ← custom tool, satu file per tool
  state.py                ← Pydantic model untuk state Flow
tests/
pyproject.toml  uv.lock
```

## ✍️ Konvensi Penulisan Kode

-   Konvensi Python mengikuti skill `python-django-fastapi` (Ruff, type hints, snake_case).
-   Definisi agent dan task di YAML (`role`, `goal`, `backstory`, `expected_output`), logika di Python.
-   Output task terstruktur dengan Pydantic (`output_pydantic`), bukan parsing teks bebas.
-   Nama agent/task snake_case dan deskriptif (`market_researcher`, `summarize_findings`).

## 🎯 Konsep Inti: *Crews* vs *Flows*

Sistem *multi-agent* di *CrewAI* terbagi menjadi dua paradigma utama yang saling melengkapi dan terstruktur sebagai berikut:

| Paradigma | Karakteristik Utama | Rekomendasi Penggunaan |
| :--- | :--- | :--- |
| **Crews** | Kolaborasi otonom antar *agents* yang memiliki peran spesifik (*role*, *goal*, *backstory*, dan *tools*). Alur kerja didikte oleh hubungan antar *tasks*. | Sangat cocok untuk tugas kreatif dan penalaran yang membutuhkan koordinasi tim secara fleksibel (seperti riset pasar komprehensif atau penulisan naskah). |
| **Flows** | Lapisan orkestrasi berbasis peristiwa (*event-driven*) untuk mengatur beberapa *crews* atau *large language models* (LLM) menggunakan kode Python reguler. | Wajib digunakan untuk alur kerja produksi yang membutuhkan *state persistence*, keputusan kondisional, proses persetujuan manusia (*human-in-the-loop*), dan pemulihan kegagalan (*error recovery*). |

```mermaid
graph TD
    User([User Request]) --> FlowStart["Flow Start (@start)"]
    FlowStart --> StateInit["State Initialization (Pydantic BaseModel)"]
    StateInit --> Crew1["Crew A (Stateless Agentic Collab)"]
    Crew1 --> Router["Router (@router)"]
    
    Router -->|If valid| Crew2["Crew B (Refining / Formatting)"]
    Router -->|Needs approval| HITL["Human-in-the-Loop Approval"]
    
    Crew2 --> FlowEnd["Flow End (Output Saved / Persisted)"]
    HITL -->|Approved| FlowEnd
    HITL -->|Rejected| Crew1
```

> [!IMPORTANT]
> **Keputusan Desain Arsitektur:**
> 1. Hindari penggunaan *crew* mandiri (*standalone crew*) untuk sistem berskala produksi yang membutuhkan audit berkala dan pelacakan status transaksi.
> 2. Gunakan *flow* sebagai pembungkus utama guna memastikan seluruh variabel status tersimpan dengan aman pada basis data (*database state*).

---

## 🌊 Pola Orkestrasi *Flows* yang Terstandardisasi

Berikut adalah implementasi *flow* terstruktur dengan penanganan *state* yang aman:

```python
from crewai.flow.flow import Flow, start, listen, router
from pydantic import BaseModel

class PipelineState(BaseModel):
    topic: str = ""
    draft: str = ""
    approved: bool = False

class ContentFlow(Flow[PipelineState]):
    @start()
    def gather_topic(self):
        # Inisialisasi awal variabel state
        self.state.topic = "Tren AI Agent di 2026"

    @listen(gather_topic)
    def run_research_crew(self):
        # Eksekusi tim agen dengan parameter masukan ter-type
        result = research_crew.kickoff(inputs={"topic": self.state.topic})
        self.state.draft = result.raw

    @router(run_research_crew)
    def route_review(self):
        # Percabangan logika deterministik berbasis kondisi state
        return "needs_human" if len(self.state.draft) > 2000 else "auto_approve"
```

### Panduan Manajemen Status (*State Management*)

1. **Definisi State yang Statis:** Selalu gunakan Pydantic *BaseModel* untuk mendefinisikan tipe data state guna mempermudah proses serialisasi ke Redis atau PostgreSQL serta mendukung pemulihan kegagalan (*checkpointing*).
2. **Visualisasi Alur Kerja:** Jalankan metode `flow.plot()` di lingkungan pengembangan lokal (*local development environment*) untuk memverifikasi logika percabangan sebelum kode didorong ke server *staging*.
3. **Persistensi Jangka Panjang:** Sematkan dekorator `@persist` pada langkah *flow* yang memakan waktu eksekusi lama (*long-running process*) agar alur dapat dilanjutkan kembali (*resume*) apabila terjadi kendala jaringan.

---

## 👥 Konfigurasi *Crew* Melalui Berkas YAML

Untuk memastikan pemisahan tanggung jawab yang jelas antara logika program dan manajemen perintah (*prompts*), gunakan pemisahan konfigurasi berbasis berkas *YAML*:

### 1. Berkas Konfigurasi Peran Agen (`config/agents.yaml`)
```yaml
researcher:
  role: "Senior Research Analyst untuk {topic}"
  goal: "Temukan data terbaru dan akurat tentang {topic}, sertakan sumber terverifikasi"
  backstory: >
    Kamu adalah analis riset berpengalaman yang selalu memverifikasi klaim
    lintas sumber sebelum menyimpulkan, dan menolak menebak kalau data tidak jelas.
  llm: anthropic/claude-3-5-sonnet
```

### 2. Berkas Konfigurasi Tugas Agen (`config/tasks.yaml`)
```yaml
research_task:
  description: >
    Riset {topic} secara mendalam. Sertakan minimal 3 sumber yang bisa diverifikasi.
    Jangan sertakan klaim tanpa sumber.
  expected_output: "Ringkasan terstruktur dengan poin utama dan sumbernya"
  agent: researcher
```

### 3. Logika Program Python
```python
from crewai.project import CrewBase, agent, task, crew
from crewai import Agent, Task, Crew

@CrewBase
class ResearchCrew:
    agents_config = "config/agents.yaml"
    tasks_config = "config/tasks.yaml"

    @agent
    def researcher(self) -> Agent:
        return Agent(
            config=self.agents_config["researcher"],
            verbose=True
        )

    @task
    def research_task(self) -> Task:
        return Task(
            config=self.tasks_config["research_task"]
        )

    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,
            tasks=self.tasks,
            process="sequential"
        )
```

---

## 💾 Memori Sistem & Pengaitan Konteks (*RAG*)

1. **Optimasi Memori Internal:** Aktifkan memori jangka pendek (*short-term memory*) atau memori entitas (*entity memory*) secara selektif. Hindari mengaktifkan seluruh memori secara bersamaan untuk mencegah pembengkakan konsumsi *token* LLM.
2. **Pencarian Dokumen Statis:** Manfaatkan modul *Knowledge API* bawaan untuk memproses dokumen statis (seperti PDF atau TXT).
3. **Pencarian Skala Besar:** Untuk kebutuhan data dinamis, bangun perkakas khusus (*custom tool*) yang terhubung langsung ke mesin pencari eksternal atau basis data vektor (*vector database*) seperti *pgvector* atau *Qdrant*.

---

## 🛡️ Aturan Keamanan & Validasi Luaran (*Guardrails*)

1. **Luaran Terstruktur (*Structured Output*):** Wajib menyertakan parameter `output_pydantic` pada *task* terakhir agar luaran sistem terjamin formatnya sebelum diproses oleh layanan hilir (*downstream services*).
2. **Validasi Aksi Kritis:** Terapkan pemeriksaan kode program (*assertion logic*) atau persetujuan manual manusia (*human-in-the-loop gate*) sebelum agen melakukan eksekusi yang tidak dapat dibatalkan, seperti transfer dana atau pengiriman dokumen eksternal ke klien.

---

## 📈 Pemantauan Aktivitas Produksi (*Observability*)

> [!WARNING]
> Sangat dilarang keras menjalankan sistem multi-agen (*multi-agent system*) pada server produksi tanpa adanya integrasi pemantauan. Investigasi kegagalan sistem non-deterministik wajib didukung oleh visualisasi jejak (*trace logs*).

1. **Integrasi Platform Tracing:** Hubungkan kode *flow* dengan platform observabilitas seperti *AgentOps*, *Langfuse*, atau *OpenTelemetry* sejak awal fase pengembangan.
2. **Analisis Efisiensi Biaya:** Lakukan pemantauan konsumsi *token* secara berkala menggunakan properti `result.token_usage` guna mendeteksi agen yang mengalami pengulangan tanpa akhir (*infinite loops*).
3. **Manajemen Antrean Antarmuka:** Gunakan sistem antrean pesan (*message queue*) seperti *Redis Streams* atau *RabbitMQ* untuk menampung request beban tinggi agar memori server tidak habis saat menjalankan beberapa instansi *crew* secara paralel.

---

## 🔐 Keamanan

-   API key LLM dari env/secret manager; tidak pernah di YAML atau kode.
-   Perlakukan input pengguna dan hasil tool (web, dokumen) sebagai data tak tepercaya: waspadai *prompt injection*, batasi tool yang bisa mengubah data atau mengirim pesan, minta persetujuan manusia untuk aksi berisiko.
-   Batasi biaya: `max_iter`, `max_rpm`, timeout, dan anggaran token per Flow.
-   Jangan kirim PII ke LLM tanpa kebutuhan dan dasar yang jelas.

## 🧪 Testing

-   Tool dan fungsi state dites sebagai fungsi Python biasa (pytest), dengan LLM di-mock.
-   Evaluasi output agent dengan dataset kecil yang tetap dan kriteria eksplisit; catat hasilnya per perubahan prompt/model.

## ❌ Hal yang Harus Dihindari dalam Rekayasa Agen

1. **Penerapan Stateless di Server Produksi:** Mengabaikan penggunaan *flow* sebagai pengendali transaksi dan membiarkan status eksekusi hilang begitu saja (*stateless*).
2. **Instruksi Agen yang Ambigu:** Menulis konfigurasi *backstory* dan *goal* yang terlalu singkat sehingga memicu agen berhalusinasi (*hallucinate*).
3. **Konsumsi API Tanpa Batas:** Membiarkan parameter jumlah iterasi maksimal (*max_iter*) kosong, yang berisiko menyebabkan pemborosan kuota API penyedia model.
4. **Penyimpanan Kredensial Keras (*Hardcoded Secrets*):** Menyimpan kunci akses API (*API key*) di dalam repositori kode. Gunakan variabel lingkungan yang aman (*secure environment variables*).

## ✅ Verifikasi

```bash
uv run ruff check . && uv run mypy src
uv run pytest
uv audit --locked
```
