# c25-agent-core

c25-agent-core — Enterprise Sovereign AIOS Node in Constellation-25 & FacePrintPay (Cygel Sampson White / #MrGGTP). Exposes 22 verified DB capabilities and 50 tracked modules with RPA + NLP build automation.

## 5-Stage RPA + NLP Build Flow
1. Instruction Input & Schema Boot (`./entrypoint_chain.sh`)
2. NLP Analysis & Biometric Auth (FacePrintPay)
3. Portal & Canvas Generation (`index.html`, `canvas.html`, `sponsorship.html`)
4. Build & Packaging (`Dockerfile`, `SHA256SUMS`)
5. Deployment & Total Recall (`c25-total-recall-manifest.json`)

## Verified Capabilities (`master_index.db`)
| Domain | Method | Endpoint | Source |
|---|---|---|---|
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/api/health` | `app.py` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/health` | `backend/index.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/register` | `backend/routes/authentication.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/login` | `backend/routes/authentication.js` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/me` | `backend/routes/authentication.js` |
| `agent_orchestration` | `PUT` | `http://127.0.0.1:8003/change-password` | `backend/routes/authentication.js` |
| `biometric_payments` | `POST` | `http://127.0.0.1:8003/create` | `backend/routes/payment.js` |
| `biometric_payments` | `POST` | `http://127.0.0.1:8003/process/:id` | `backend/routes/payment.js` |
| `biometric_payments` | `GET` | `http://127.0.0.1:8003/:id` | `backend/routes/payment.js` |
| `biometric_payments` | `GET` | `http://127.0.0.1:8003/user/history` | `backend/routes/payment.js` |
| `biometric_payments` | `POST` | `http://127.0.0.1:8003/:id/refund` | `backend/routes/payment.js` |
| `biometric_payments` | `POST` | `http://127.0.0.1:8003/webhook` | `backend/routes/payment.js` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/` | `backend/routes/search.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/index` | `backend/routes/search.js` |
| `agent_orchestration` | `DELETE` | `http://127.0.0.1:8003/:type/:id` | `backend/routes/search.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/bulk` | `backend/routes/search.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/single` | `backend/routes/upload.js` |
| `agent_orchestration` | `POST` | `http://127.0.0.1:8003/multiple` | `backend/routes/upload.js` |
| `agent_orchestration` | `DELETE` | `http://127.0.0.1:8003/:filename` | `backend/routes/upload.js` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/files` | `backend/routes/upload.js` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/forecast` | `backend/routes/weather.js` |
| `agent_orchestration` | `GET` | `http://127.0.0.1:8003/cache/clear` | `backend/routes/weather.js` |
