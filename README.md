# Danylo Liaudanskyi

**PhD student in radio engineering · DevOps / MLOps engineer** · Kyiv, Ukraine

I study how video from remotely operated robots behaves on unstable radio links, and I build the models and test benches to measure it.

## Research

**Thesis topic:** *Methods of adaptive video signal processing in automated robotic systems*
Department of Applied Radio Engineering, Igor Sikorsky Kyiv Polytechnic Institute

When a robot is driven by video, the operator needs a picture that is current, not just sharp. I work on what happens to that picture when the link fails or slows down:

- **Video over satellite and cellular links:** short outages, queueing and packet loss on Starlink, LTE and 5G
- **The whole video path:** encoder, transport, receive buffer, decoder and screen, and how each stage adds delay or stale frames
- **Channel modelling:** simulating a Starlink link from measured traces to test video streams repeatably
- **Lightweight methods:** using motion telemetry to keep the operator's view up to date, within a robot's limited computing budget

Applications: infrastructure inspection, agriculture, mining, and search and rescue.

**How I work:** I fix the success criteria before running an experiment, compare against the strongest simple baseline, and count negative results as results.

## Publications

- *Multi-Criteria Evaluation of Video Deblurring Algorithms for Deployment in Autonomous Robotic Systems*. Accepted, Visnyk NTUU KPI, Series Radiotekhnika Radioaparatobuduvannia

## Side project: a smart home that handles power outages

A Home Assistant system I write and run at home (private code):

- **Energy:** reads the home battery over Bluetooth LE and the inverter over the network, detects grid outages, and controls heavy appliances by rules
- **Voice:** an assistant that speaks Ukrainian, with a wake word I trained myself, local speech recognition and synthesis, and an LLM for open questions and web search
- **Reliability:** test harnesses for the automation rules, alerts, backups and measured availability

## Engineering

I also build cloud infrastructure, data pipelines and ML delivery.

| Area | Tools |
|---|---|
| Languages | Python, Go, Rust, TypeScript, C++, Bash |
| Video and signals | FFmpeg, PyAV, GStreamer, OpenCV, NumPy, SciPy, CUDA |
| AI and ML | PyTorch, scikit-learn, Claude API, Amazon Bedrock, Gemini API, Claude Code, multi-agent LLM pipelines |
| MLOps and data | MLflow, DVC, Airflow, AWS Glue, pandas |
| Infrastructure | AWS, Kubernetes, Helm, Docker, Terraform, Terragrunt |
| Delivery | GitHub Actions, GitLab CI, Jenkins, Argo CD |
| Monitoring | Prometheus, Grafana |
| Smart home | Home Assistant, Bluetooth LE, Whisper, Piper, openWakeWord |

**Public code:** [k8s-controllers-template](https://github.com/dan-liaudanskyi-odd/k8s-controllers-template), the basics of Kubernetes controllers in Go
