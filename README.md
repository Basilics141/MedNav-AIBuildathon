<div align="center">

# MedNav

### Turning confusing medical reports into clear next steps.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_MedNav-0891B2?style=for-the-badge)](https://mednav-ai-buildathon.vercel.app/)
[![Video Demo](https://img.shields.io/badge/Video_Demo-Watch_on_Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/c1984a476403404897623fedd519924b)

![UP School](https://img.shields.io/badge/UP_School_AI_Buildathon-Top_30-8B5CF6?style=flat-square)
![Vercel](https://img.shields.io/badge/Live_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_API-Llama_3-F55036?style=flat-square)
![JavaScript](https://img.shields.io/badge/Vanilla-JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-Radar-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)
![html2pdf](https://img.shields.io/badge/html2pdf.js-Export-555555?style=flat-square)

<br><br>

<img src="https://github.com/user-attachments/assets/63055162-6bd1-479f-b09e-9c79dc949cbe" width="98%" alt="Results dashboard" />

<img src="https://github.com/user-attachments/assets/be4e1081-af14-43d3-8621-01e04bd73dce" width="48%" alt="Report type selection" /> <img src="https://github.com/user-attachments/assets/a570c0fd-21aa-434f-993d-e5bb2e005eaf" width="48%" alt="PDF export and assistant" />

<br><br>

<img src="https://github.com/user-attachments/assets/ebdc278f-5b55-4fff-a3ae-f83f9b783a6c" width="19.8%" alt="Mobile: report input" /> <img src="https://github.com/user-attachments/assets/433ce9e3-a3bb-4bf4-a4e7-45b27fed70a0" width="18.2%" alt="Mobile: anatomical map" /> <img src="https://github.com/user-attachments/assets/e435dd68-d001-43bc-a48c-180e4bf5e0ce" width="19.8%" alt="Mobile: radar and chat" /> <img src="https://github.com/user-attachments/assets/e5cb1d10-b221-4ddb-9559-51c0bdb0cbf5" width="17.1%" alt="Mobile: health radar" /> <img src="https://github.com/user-attachments/assets/5752faa1-f097-4d0e-8a70-d527bd6839b8" width="17.1%" alt="Mobile: doctor questions" />

</div>

<details>
<summary><b>🇹🇷 Türkçe Özet</b></summary>
<br>

**Problem:** Tahlil, görüntüleme ve patoloji raporlarındaki yoğun tıbbi terimler hastada kaygı yaratıyor, doktorla iletişimi zorlaştırıyor.

**Çözüm:** MedNav raporu sade dile çeviriyor, anlatımı hasta profiline (yetişkin, çocuk, yaşlı) göre ayarlıyor, bulguları anatomik harita ve radar grafiğiyle gösteriyor, doktora sorulacak soruları hazırlıyor ve sonucu PDF'e dönüştürüyor.

**Hikâye:** Sağlık verisi en kritik bilgilerimizden biri, ama çoğu zaman anlaşılmaz bir dilin arkasında kalıyor. MedNav, teknolojinin insan hayatına doğrudan dokunan bir köprü olabileceği inancıyla doğdu.

</details>

---

## At a Glance

| Area | Details |
|---|---|
| **Product** | AI assistant that explains medical reports in plain Turkish |
| **Recognition** | Top 30, UP School AI Buildathon |
| **Role** | Product PRD, UX design, frontend and AI engineering |
| **Stack** | HTML5, Vanilla JS, Tailwind CSS, Groq API (Llama 3), Chart.js, html2pdf.js |
| **Status** | Buildathon prototype, live on Vercel |

---

## The Problem & Solution

Lab, imaging and pathology reports are written for clinicians. Patients are left anxious, and conversations with their doctor start from confusion.

**MedNav turns the report into a plain-language explanation, a visual overview and a list of questions to bring to the appointment.**

## Core Capabilities

| Capability | What you get |
|---|---|
| **3 report pipelines** | Lab tests, imaging (MRI, CT, X-ray, ultrasound) and pathology |
| **3 patient profiles** | *Self*; *My Child*, with child-friendly metaphors; *Elderly Relative*, in calm and simple language |
| **Visual health dashboard** | Anatomical map, clinical summary and a Chart.js radar (metabolism, immunity, cellular resilience, energy, detox) |
| **Follow-up & doctor prep** | Report-aware Llama 3 chat and "Ask your doctor" questions |
| **One-click PDF** | A tidy, device-independent export with `html2pdf.js` |

The radar is an AI-generated illustration, not a clinical measurement.

---

## System Flow

```mermaid
flowchart TB
    A["Report input<br/>Lab · Imaging · Pathology"]
    P["Patient profile"]
    L["Prompt & persona layer"]
    G["Groq API<br/>Llama 3 70B"]
    O["Structured output<br/>Summary · Map · Radar<br/>Questions · Chat"]
    E["PDF export<br/>html2pdf.js"]
    A --> L
    P --> L
    L --> G --> O --> E
```

> [!IMPORTANT]
> **MedNav is not a diagnostic tool.** It is an AI prototype that supports health literacy and preparation for a doctor's visit. AI output can be wrong or incomplete. Always consult a qualified physician, and do not enter identifying personal information.

---

## Limitations & Production Roadmap

This is a buildathon prototype. My next steps toward production:

| # | Step | Why |
|:---:|---|---|
| 1 | Mask PII (name, national ID, protocol number) before LLM calls | A step toward KVKK / HIPAA compliance |
| 2 | Add PDF upload and OCR | Remove manual copy and paste |
| 3 | Add schema validation plus a source and warning layer | Handle low-confidence medical output safely |

---

## Quickstart

<details>
<summary><b>Run locally</b></summary>
<br>

```bash
git clone https://github.com/Basilics141/MedNav-AIBuildathon.git
cd MedNav-AIBuildathon
```

Add your own Groq API key (see `api.js`) without committing it, then open `index.html` with a local server such as the Live Server extension.

</details>

---

## How I Built It

I wrote the PRD, designed the user experience and built the product with an AI-assisted workflow in Cursor IDE (Antigravity), also drawing on Gemini Pro 3.1 and Claude 3 Haiku. The goal was simple: make a complex report feel understandable and less frightening.

---

<div align="center">

[Live Demo](https://mednav-ai-buildathon.vercel.app/) · [Video Demo](https://www.loom.com/share/c1984a476403404897623fedd519924b) · [LinkedIn](https://www.linkedin.com/in/reyhan-mendi)

*Built by Reyhan Mendi*

</div>
