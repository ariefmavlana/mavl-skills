---
name: ai-engineering-crewai
description: Gunakan skill ini untuk membangun sistem multi-agent dengan CrewAI — mendefinisikan Agent/Task/Crew, membangun Flow event-driven, memilih antara Crew vs Flow, integrasi tool/MCP, memory/state persistence, atau deployment agent ke production.
---

# 🤖 AI Engineering — CrewAI & Agentic Workflows

## 🎯 Konsep Inti: Crews vs Flows

Sistem multi-agent di CrewAI terbagi menjadi dua paradigma utama yang saling melengkapi:

*   **Crew:** Tim agent berbasis peran (*role, goal, backstory, tools*) yang berkolaborasi secara otonom melalui delegasi tugas dan pengambilan keputusan dinamis. Sangat cocok untuk tugas yang membutuhkan fleksibilitas tinggi dan "penalaran tim" (mis. riset pasar, pembuatan & penyuntingan konten).
*   **Flow:** Lapisan orkestrasi *event-driven* di atas Python biasa yang memberikan kontrol presisi: branching (percabangan), state management, human-in-the-loop (HITL), error recovery, dan checkpointing. Flow membungkus satu atau lebih Crew dan LLM langsung di dalam method ber-decorator `@start`, `@listen`, atau `@router`.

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
> **Poin Keputusan Desain (Aturan Praktis):**
> * Gunakan **Crew standalone** hanya untuk tugas sekali-jalan (*single-run*) yang sederhana dan membutuhkan otonomi penuh tanpa intervensi.
> * Gunakan **Flow** untuk sistem produksi yang membutuhkan state yang bertahan (*state persistence*), percabangan kondisional, mekanisme retry, integrasi database, atau interaksi manusia (HITL). **Flow adalah default untuk aplikasi tingkat produksi.**

---

## 🌊 Pola Flow yang Direkomendasikan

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
        # Inisialisasi state awal
        self.state.topic = "Tren AI Agent di 2026"

    @listen(gather_topic)
    def run_research_crew(self):
        # Menjalankan Crew di dalam langkah orkestrasi
        result = research_crew.kickoff(inputs={"topic": self.state.topic})
        self.state.draft = result.raw

    @router(run_research_crew)
    def route_review(self):
        # Percabangan logika deterministik berdasarkan hasil LLM
        return "needs_human" if len(self.state.draft) > 2000 else "auto_approve"
```

> [!TIP]
> * **State Ter-Type:** Selalu definisikan state Flow menggunakan Pydantic `BaseModel` agar mempermudah serialisasi state ke database/cache dan mendukung checkpointing.
> * **Visualisasi Alur:** Jalankan `flow.plot()` saat pengembangan untuk memvisualisasikan grafik alur eksekusi dan memverifikasi logika percabangan secara visual.
> * **Checkpointing & Persistensi:** Gunakan decorator `@persist` untuk Flow yang butuh waktu eksekusi lama (*long-running*) agar state dapat dipulihkan (*resume*) saat sistem terputus.

---

## 👥 Pola Crew & Konfigurasi YAML

*   **Spesifisitas Backstory:** Definisikan agent dengan *role*, *goal*, dan *backstory* yang **spesifik dan konkret**. Hindari kalimat ambigu agar agent tidak berimprovisasi/berhalusinasi secara liar.
*   **Separasi Prompts (YAML):** Pisahkan konfigurasi agent dan task ke file YAML (`agents.yaml`, `tasks.yaml`) untuk mempercepat iterasi prompt tanpa perlu melakukan deploy ulang kode Python.
*   **Cegah Loop Delegasi:** Hindari dependensi melingkar (*circular delegation*) di mana Agent A terus-menerus mendelegasikan tugas ke Agent B dan sebaliknya.

### Contoh Konfigurasi

```yaml
# config/agents.yaml
researcher:
  role: "Senior Research Analyst untuk {topic}"
  goal: "Temukan data terbaru dan akurat tentang {topic}, sertakan sumber terverifikasi"
  backstory: >
    Kamu adalah analis riset berpengalaman yang selalu memverifikasi klaim
    lintas sumber sebelum menyimpulkan, dan menolak menebak kalau data tidak jelas.
  llm: anthropic/claude-3-5-sonnet
```

```yaml
# config/tasks.yaml
research_task:
  description: >
    Riset {topic} secara mendalam. Sertakan minimal 3 sumber yang bisa diverifikasi.
    Jangan sertakan klaim tanpa sumber.
  expected_output: "Ringkasan terstruktur dengan poin utama dan sumbernya"
  agent: researcher
```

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

## 💾 Memory & Grounding (RAG)

*   **Memory Bawaan:** CrewAI menyediakan *short-term*, *long-term*, dan *entity memory*. Aktifkan hanya jenis memori yang benar-benar relevan dengan usecase untuk menghindari pembengkakan token dan latensi.
*   **Grounding (Knowledge):** Gunakan API `Knowledge` bawaan CrewAI untuk mengindeks dokumen statis (PDF, CSV, TXT) secara lokal. Untuk pencarian data dinamis atau repositori skala besar, buat **Custom Tool** yang terhubung ke Vector Database eksternal (seperti pgvector atau Qdrant) untuk menjamin akurasi data.

---

## 🛡️ Guardrails & Validasi Output

*   **Structured Output:** Selalu tentukan `output_pydantic` pada task akhir agar output LLM dipaksa masuk ke struktur data yang tervalidasi sebelum dibaca oleh sistem downstream.
    ```python
    from pydantic import BaseModel

    class ResearchOutput(BaseModel):
        summary: str
        sources: list[str]

    research_task = Task(..., output_pydantic=ResearchOutput)
    ```
*   **Action Gate:** Tambahkan validasi terprogram (*assertion logic*) atau persetujuan manusia (*human gate*) sebelum output agen memicu aksi nyata yang merusak atau berbayar (seperti mengirim email ke klien atau memproses transaksi finansial).

---

## 📈 Observability & Tracing Produksi

> [!WARNING]
> Menjalankan multi-agent system di tingkat produksi tanpa sistem tracing/pemantauan adalah tindakan berisiko tinggi. Karena agent bersifat non-deterministik, investigasi kegagalan harus didukung oleh visualisasi log eksekusi.

*   Integrasikan project Anda dengan platform observabilitas seperti **AgentOps**, **Langfuse**, atau **OpenTelemetry** pada tahap awal pengembangan.
*   Pantau penggunaan token (`result.token_usage`) di setiap akhir kickoff untuk mendeteksi pembengkakan biaya akibat loop percakapan agent yang tidak efisien.
*   Gunakan antrean pesan (*message queue* seperti Redis Streams, RabbitMQ, atau Celery) untuk melayani eksekusi agent skala besar, karena setiap kickoff Crew menahan state memory yang intensif.

---

## ❌ Hal yang Harus Dihindari

*   **Stateless di Production:** Memakai Crew standalone tanpa pembungkus Flow untuk sistem produksi jangka panjang yang membutuhkan pelacakan status.
*   **Ambiguous Instructions:** Menulis deskripsi agent/task yang terlalu pendek dan tidak spesifik yang mengakibatkan agent berhalusinasi.
*   **Unmonitored API Consumption:** Menjalankan loop eksekusi agent secara tak terbatas tanpa batas maksimal iterasi (*max_iter*).
*   **Hardcoded Secrets:** Memasukkan token API provider LLM (seperti `OPENAI_API_KEY` atau `ANTHROPIC_API_KEY`) langsung ke dalam source code. Gunakan secure environment variables.
