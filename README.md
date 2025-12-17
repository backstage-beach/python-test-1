# python-test-1

python-test-1

## 🚀 Quick Start

### Prerequisites

- Python 3.11+
- Docker
- AWS CLI configured
- Access to EKS cluster

### Local Development

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r app/requirements.txt

# Run locally
cd app && python app.py
```

Visit http://localhost:8080

### Deploy to EKS

1. Push changes to `main` branch to build the Docker image
2. Go to **Actions** → **Deploy to EKS** → **Run workflow**

## 📁 Project Structure

```
.
├── app/                    # Application code
│   ├── app.py             # Flask application
│   ├── Dockerfile         # Container build
│   └── requirements.txt   # Python dependencies
├── charts/                 # Helm charts
│   └── python-test-1/
├── docs/                   # Documentation (TechDocs)
├── .github/workflows/      # CI/CD pipelines
└── catalog-info.yaml       # Backstage catalog entry
```

## 📖 Documentation

Full documentation is available in Backstage TechDocs.

## 🔗 Links

- [ArgoCD Application](https://argocd.demotw.com/applications/python-test-1)
- [Backstage Catalog](https://backstage.demotw.com/catalog/default/component/python-test-1)

## 👥 Owner

group:default/backstage-team
