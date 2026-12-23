\# The-Hunt 🎯



AI-powered career intelligence and job discovery platform featuring \*\*Hunter\*\*, a locally hosted AI assistant.



!\[Ollama](https://img.shields.io/badge/Ollama-Local\_LLM-black)

!\[Qwen3](https://img.shields.io/badge/Qwen3-4B-blue)

!\[Status](https://img.shields.io/badge/Status-In\_Development-orange)



\## Overview



The-Hunt aims to simplify job discovery, resume analysis,

technical interview preparation and career development

using AI and open-source technologies.



Hunter is designed to operate locally without requiring

paid AI APIs.



\## Current Capabilities



\- Local LLM inference using Ollama and Qwen3 4B.

\- Customized AI assistant using an Ollama Modelfile.

\- REST API communication and testing.

\- Job description analysis.

\- Skill-match percentage evaluation.

\- Technical skill gap identification.

\- Interview preparation assistance.

\- GPU-accelerated inference.



\## Technology Stack



| Component | Technology |

|---|---|

| AI Model | Qwen3 4B |

| Inference Engine | Ollama |

| Model Configuration | Modelfile |

| API Communication | REST / JSON |

| GPU | NVIDIA RTX 3070 Laptop GPU |

| Version Control | Git and GitHub |



\## Current Architecture



```mermaid

flowchart LR

&#x20;   U\[User / API Client] --> O\[Ollama REST API]

&#x20;   O --> H\[Hunter AI Assistant]

&#x20;   H --> Q\[Qwen3 4B]

&#x20;   Q --> G\[NVIDIA GPU]

```



\## Getting Started



Install Ollama from https://ollama.com.



Clone the repository:



```bash

git clone https://github.com/knightmare-bee/The-Hunt.git

cd The-Hunt

```



Download the base model:



```bash

ollama pull qwen3:4b

```



Create and run Hunter:



```bash

ollama create hunter -f hunter/Modelfile

ollama run hunter

```



\## Performance Benchmark



Initial base-model inference test:



| Metric | Result |

|---|---|

| GPU | NVIDIA RTX 3070 Laptop |

| VRAM Capacity | 8 GB |

| Model | Qwen3 4B |

| Generation Speed | Approximately 90 tokens/sec |

| Observed VRAM Usage | Approximately 3.1 GB |



Results are from an initial local test and may vary

depending on workload and hardware.



\## Development Roadmap



\- \[x] Local LLM installation and configuration

\- \[x] Hunter AI assistant customization

\- \[x] REST API testing

\- \[x] GPU inference benchmarking

\- \[x] Initial job description analysis

\- \[ ] Java backend integration

\- \[ ] Web-based chatbot interface

\- \[ ] Resume parsing and analysis

\- \[ ] Retrieval-Augmented Generation (RAG)

\- \[ ] Vector database integration

\- \[ ] Verified job discovery integrations

\- \[ ] AI agents and tool integration

\- \[ ] Docker containerization

\- \[ ] CI/CD automation

\- \[ ] Kubernetes deployment

\- \[ ] AWS cloud deployment



\## Known Limitations



\- Live job discovery is not yet integrated.

\- AI-generated recommendations require verification.

\- Reasoning output filtering currently uses a workaround.

\- Structured response validation is under development.



\## Author



\*\*G. Mohith Harsha\*\*



Cloud, DevOps and AI enthusiast.



GitHub: https://github.com/knightmare-bee



\---



The-Hunt is an ongoing hands-on learning and engineering

project exploring AI integration, DevOps and cloud technologies.



