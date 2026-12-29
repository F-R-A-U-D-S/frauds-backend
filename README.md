# frauds-backend

The API for [F.R.A.U.D.S](https://github.com/F-R-A-U-D-S), an explainable fraud detection platform. It accepts a bank's transaction CSV, scores every transaction, explains what it flagged and produces CSV and PDF reports.

## How a file is processed

1. **Validate:** checks the file type, the 20 MB limit and the bank's saved column mapping.
2. **Clean:** removes duplicates, fills missing values and standardizes types.
3. **Encrypt and store:** encrypts the file with its own Fernet key, then stores it on S3 with KMS encryption.
4. **Score:** runs XGBoost, Random Forest, Isolation Forest and five rules, then combines them into one review priority.
5. **Explain:** uses SHAP values to list the top reasons behind each XGBoost flag.
6. **Report:** returns results for the dashboard, or emails a download link that expires after 30 minutes.

The five rules are:

- Country change within 60 minutes
- New country with an unusually high amount
- Spending spike at a merchant not used recently
- Online purchase at a rarely used merchant for an unusually high amount
- Three or more transactions within 10 minutes

## Built with

FastAPI, SQLAlchemy with SQLite, scikit-learn, XGBoost, SHAP, pandas, ReportLab, and AWS (S3, KMS, SES, EC2). Passwords are hashed with Argon2 and sessions use JWTs.

## Getting started

You need Python 3.11, and an AWS account with an S3 bucket and a KMS key. Uploads and scoring do not work without them.

```bash
git clone https://github.com/F-R-A-U-D-S/frauds-backend.git
cd frauds-backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET=your-bucket
KMS_KEY_ID=your-kms-key-arn
FRONTEND_BASE_URL=http://localhost:5173
```

Start the server:

```bash
uvicorn app.main:app --reload
```

The API runs on `http://127.0.0.1:8000`, with interactive docs at `/docs`. There is no public sign-up: an admin creates each account.

## Main endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/login` | Sign in and get a token |
| POST | `/schema/save` | Save a bank's column mapping |
| POST | `/upload/file/` | Validate, clean and store a CSV |
| POST | `/predict/` | Score an uploaded file |
| GET | `/report/fraud_table_breakdown/{key}` | Flagged transactions with reasons |
| POST | `/export/request?format=pdf` | Email a CSV or PDF report link |
| GET, POST, PUT, DELETE | `/users` | Manage users (admin only) |
| GET | `/admin/stats` | Usage and activity (admin only) |

### Expected columns

After mapping, each file needs `timestamp`, `merchant`, `mcc`, `amount`, `channel`, `city` and `country`.

## Project structure

```
app/
├── core/      Settings, authentication, encryption and S3
├── db/        Database models and session
├── ml/        Features, scoring, explanations and trained models
├── routes/    API endpoints
├── schemas/   Request schemas
└── services/  Upload, cleaning, prediction, reports and email
```

The models are trained in [frauds-model](https://github.com/F-R-A-U-D-S/frauds-model).

## Deployment

Pushing to the `ec2-deployment` branch deploys to EC2 through GitHub Actions.


Test User Signup
{
  "name": "TestUser",
  "username": "testuser",
  "title": "security",
  "employee_number": 12345,
  "password": "test123"
}

Test User Login
{
  "username": "testuser",
  "password": "test123"
}
