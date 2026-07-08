---
name: ai-engineering-crewai
description: Gunakan skill ini untuk membangun sistem multi-agent dengan CrewAI — mendefinisikan Agent/Task/Crew, membangun Flow event-driven, memilih antara Crew vs Flow, integrasi tool/MCP, memory/state persistence, atau deployment agent ke production.
---

# AI Engineering — CrewAI

## Konsep inti: Crews vs Flows

- **Crew** = tim agent berbasis peran (role, goal, backstory, tools) yang berkolaborasi secara otonom lewat delegasi dan pengambilan keputusan dinamis. Cocok untuk task yang butuh fleksibilitas dan "penalaran tim" — riset, penulisan, review konten.
- **Flow** = lapisan orkestrasi event-driven di atas Python biasa, dipakai untuk kontrol presisi: branching, state management, human-in-the-loop, error recovery, checkpointing. Flow membungkus Crew dan/atau pemanggilan LLM langsung di dalam method yang di-decorate `@start`, `@listen`, `@router`.
- **Aturan praktis:** pakai Crew murni untuk task sekali-jalan yang sederhana dan butuh otonomi tinggi. Begitu butuh state yang bertahan antar langkah, percabangan kondisional, retry/recovery, atau kombinasi banyak Crew berurutan — bungkus dengan Flow. Untuk apa pun yang akan jalan di production, defaultkan ke Flow karena Crew standalone bersifat stateless (tidak mengingat run sebelumnya) dan tidak punya kontrol percabangan di level orkestrasi.

## Pola Flow yang direkomendasikan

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
        self.state.topic = "..."

    @listen(gather_topic)
    def run_research_crew(self):
        result = research_crew.kickoff(inputs={"topic": self.state.topic})
        self.state.draft = result.raw

    @router(run_research_crew)
    def route_review(self):
        return "needs_human" if len(self.state.draft) > 2000 else "auto_approve"
```

- State Flow **selalu** lewat Pydantic `BaseModel` — ini memberi state yang typed dan serializable, sehingga bisa di-checkpoint dan resume.
- Panggil `flow.plot()` untuk generate diagram HTML interaktif dari alur — pakai ini untuk cek logic percabangan sebelum benar-benar dijalankan dan membakar budget API.
- Gunakan checkpointing/`@persist` untuk Flow yang long-running atau butuh human-in-the-loop (HITL) approval di tengah jalan — supaya proses bisa resume dari state terakhir, bukan mengulang dari awal kalau terputus.

## Pola Crew yang direkomendasikan

- Definisikan agent dengan role, goal, backstory yang **spesifik dan konkret** — role/backstory yang vague adalah penyebab utama halusinasi perilaku agent (agent "mengarang" cara kerja karena instruksinya ambigu).
- Set `verbose=True` saat development untuk melihat reasoning chain lengkap; matikan di production demi biaya/log volume, gantikan dengan observability tool (lihat bagian observability).
- Pisahkan konfigurasi agent/task ke file YAML (`agents.yaml`, `tasks.yaml`) daripada hardcode string panjang di kode Python — memudahkan iterasi prompt tanpa redeploy kode.
- Hindari **circular delegation** antar agent (agent A delegasi ke B, B delegasi balik ke A) — ini bisa membuat crew berputar tanpa hasil dan membakar token.
- Task description harus spesifik dan actionable — instruksi vague menghasilkan output vague; ini pola yang sama seperti prompting LLM biasa, tapi dampaknya berlipat di sistem multi-agent karena tiap agent bisa memperkuat ambiguitas agent sebelumnya.

## Konfigurasi YAML (agents.yaml / tasks.yaml)

```yaml
# config/agents.yaml
researcher:
  role: "Senior Research Analyst untuk {topic}"
  goal: "Temukan data terbaru dan akurat tentang {topic}, sertakan sumber"
  backstory: >
    Kamu adalah analis riset berpengalaman yang selalu memverifikasi klaim
    lintas sumber sebelum menyimpulkan, dan menolak menebak kalau data tidak jelas.
  llm: anthropic/claude-sonnet-4-5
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
        return Agent(config=self.agents_config["researcher"], tools=[SerperDevTool()])

    @task
    def research_task(self) -> Task:
        return Task(config=self.tasks_config["research_task"])

    @crew
    def crew(self) -> Crew:
        return Crew(agents=self.agents, tasks=self.tasks, process="sequential")
```

Pisahkan konfigurasi ke YAML seperti ini memudahkan iterasi prompt tanpa menyentuh kode Python, dan memudahkan review perubahan prompt lewat diff biasa.

## Memory & knowledge (dasar RAG dalam CrewAI)

- CrewAI punya beberapa jenis memory bawaan: **short-term** (konteks dalam satu eksekusi), **long-term** (belajar dari eksekusi sebelumnya, disimpan lintas run), dan **entity memory** (informasi terstruktur tentang entitas spesifik yang muncul berulang). Aktifkan hanya yang memang dibutuhkan use case — mengaktifkan semua jenis memory tanpa alasan menambah biaya dan latensi tanpa manfaat jelas.
- Untuk grounding jawaban ke dokumen/data spesifik (pola RAG), gunakan fitur **Knowledge** bawaan CrewAI (mendukung sumber seperti file teks/PDF/CSV yang diindeks otomatis) untuk kasus sederhana; untuk kebutuhan retrieval yang lebih kompleks/skala besar, hubungkan ke vector store eksternal (Qdrant/pgvector) lewat tool custom atau MCP server, dan jangan andalkan LLM untuk "mengingat" fakta yang seharusnya diambil dari sumber otoritatif.

## Guardrails & validasi output

- Gunakan `output_pydantic` pada `Task` untuk memaksa output task berbentuk schema Pydantic yang tervalidasi — jangan mengandalkan LLM untuk selalu mengembalikan format yang benar tanpa validasi struktural.
  ```python
  from pydantic import BaseModel

  class ResearchOutput(BaseModel):
      summary: str
      sources: list[str]

  research_task = Task(..., output_pydantic=ResearchOutput)
  ```
- Untuk task yang hasilnya akan memicu aksi otomatis (kirim email, ubah data, transaksi), tambahkan lapisan validasi/approval eksplisit di luar LLM (business rule check, atau human-in-the-loop lewat Flow) — jangan biarkan output LLM langsung memicu aksi sensitif tanpa gate tambahan.

## LLM & provider

- CrewAI native mendukung banyak provider OpenAI-compatible (OpenAI, Anthropic, Ollama, OpenRouter, DeepSeek, vLLM, Cerebras, dll) — untuk model Claude, gunakan string model dengan prefix `anthropic/` dan set `ANTHROPIC_API_KEY`.
- Untuk eksperimen lokal/gratis, Ollama adalah pilihan wajar untuk task ringan (formatting, ekstraksi sederhana); untuk reasoning kompleks di production, tetap gunakan model cloud kelas atas.
- Monitor `result.token_usage` di setiap kickoff untuk melacak biaya — jangan asumsikan biaya tanpa mengukur, karena cost per run bisa bervariasi jauh tergantung panjang context dan jumlah agent.

## Tooling & integrasi

- CrewAI mendukung integrasi **MCP** dan **A2A** untuk menghubungkan agent ke tool eksternal/agent lain — manfaatkan ini alih-alih menulis tool custom dari nol kalau server MCP yang relevan sudah tersedia.
- Untuk tool custom, class tool harus mendefinisikan schema input yang jelas (Pydantic) — tool dengan schema longgar membuat agent lebih sering salah memanggilnya.

## Production checklist

- **Persistence layer**: gunakan external memory (mis. Mem0 + Qdrant/pgvector) untuk state yang harus bertahan lintas proses/restart — jangan andalkan penyimpanan lokal ephemeral di dalam container.
- **Observability**: hubungkan ke AgentOps/Langfuse/OpenTelemetry collector sebelum ship ke production — tanpa trace, debugging agent yang gagal di production nyaris mustahil.
- **Skala eksekusi**: setiap eksekusi crew menahan state, memory, dan koneksi tool selama durasi run — arsitektur scaling yang wajar adalah queue-based (SQS/RabbitMQ/Redis Streams) dengan worker yang menyelesaikan satu eksekusi penuh sebelum mengambil job berikutnya, bukan load-balance biasa di tengah eksekusi.
- Jangan containerize/deploy crew yang belum pernah berhasil jalan penuh di development — validasi lokal dulu.
- Simpan API key LLM di secret manager, jangan hardcode.

## Jebakan umum

- Role/backstory agent yang vague → agent berimprovisasi dengan cara tidak terduga (halusinasi peran).
- Delegasi melingkar antar agent yang tidak pernah convergen ke hasil akhir.
- Menjalankan Crew stateless untuk use case yang sebenarnya butuh state lintas eksekusi — harusnya dibungkus Flow.
- Tidak memonitor token usage sampai tagihan API membengkak.
- Mencampur versi CrewAI antar environment (dev pakai versi baru, production masih lama) — selalu pin versi persis (`crewai==<versi>`) di semua environment.

## Hindari

- Menyamakan Crew dengan Flow — keduanya melayani kebutuhan berbeda, jangan pakai satu untuk semua kasus.
- Menaruh reasoning/business logic penting hanya di system prompt agent tanpa validasi struktural (Pydantic output) untuk hasil yang harus diproses lebih lanjut oleh sistem lain.
