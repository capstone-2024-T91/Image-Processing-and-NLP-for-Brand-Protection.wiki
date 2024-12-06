# Summary Page

## Team Contributions and Time Spent: (Issues opened and coding on a rolling basis throughout the semester)
| Member       | Contributions                                       | Time Spent |
|--------------|-----------------------------------------------------|------------|
| **Youssef Chouay** | Model fine-tuning, metrics reporting| 1-4 months  |
| **Ayman Ben-naceur** | API architecture, Deployment (Docker, Nginx, SSL), Postman testing| 1-4 months|
| **Tawfiq Abubaker** | Phishing endpoints, Deployment (Docker, Nginx, SSL), Postman testing| 1-4 months|
| **Marouane Bouzzit** | Frontend extension, bug fixes, documentation alignment | 1-4 months|

## Work Completed
- RESTful API with phishing detection models (OpenAI, local, RoBERTa, DistilBert).
- Backend deployment on Hetzner VPS with Docker and Nginx.
- Secure HTTPS setup and endpoint testing via Postman.
- Functional frontend extension.

## Challenges and Resolutions
- **Model Integration**: Unified interface for API and local models.
- **SSL Issues**: Fixed Nginx configs and automated Certbot setup.
- **Request Errors**: Improved input validation in `api.py`.
- **Frontend Bugs**: Fixed multiple frontend bugs.

## Updates from Proposal
- Added multi-model support (local, OpenAI, etc.).
- Deployment switched to Hetzner VPS for cost efficiency (From EC2).
- Expanded documentation and examples for Postman testing.

## Next Steps
- Add model feedback features.
- Scale deployment.
- Improve classification features in the API.
