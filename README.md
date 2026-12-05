# 🧰 Menu-Based Portfolio

A personal portfolio site that doubles as a **menu-driven launcher for automation projects** — Linux, Docker, AWS and Python utilities — served from a Linux web server, plus a **Flask service that pulls AWS CloudWatch logs** on demand.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## ✨ What's inside
- **Responsive portfolio** (HTML, CSS, Bootstrap, JS) — about, education, experience and project showcase
- **Project menu** linking to mini-tools: Linux terminal, Docker automation, bulk email, Python SMS, geo-coordinates, live HTML interpreter, JS camera, to-do app, resume section classifier and more
- **CloudWatch log fetcher** (`Logs.py`) — Flask + boto3 API that fetches a log stream for a given log group and serves it to the UI

## 📡 Log service API
| Method | Endpoint | Description |
|---|---|---|
| POST | `/get-credentials` | Accepts log group/stream (and AWS credentials) and fetches the logs |
| GET | `/logs` | Returns the fetched logs |

## 🗂️ Structure
```
Logs.py                                   # Flask CloudWatch log service
MENU-PROJECT-main/www/html/myportfolio/   # Portfolio site (deploy to /var/www/html)
```

## 🚀 Run locally
```bash
pip install flask flask-cors boto3
python Logs.py
# open MENU-PROJECT-main/www/html/myportfolio/index.html, or serve it with Apache/httpd on Linux
```
