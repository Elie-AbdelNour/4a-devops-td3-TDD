# Installation de l'environnement

## Prerequis

- **Python**:
  - Windows: `winget install Python.Python.3.12`
  - Linux: `sudo apt update && sudo apt install python3 python3-venv`
- **Git** :
  - Windows: `winget install Git.Git`
  - Linux: `sudo apt install git`
- **pip**:
  - Windows : `py -m ensurepip --upgrade`
  - Linux: `sudo apt install python3-pip`
- **VSC** :
  - Windows: `winget install Microsoft.VisualStudioCode`
  - Linux: `sudo snap install code --classic`

## Creer l'environnement Virtuel

Windows: py -m venv .venv
Linux: python3 -m venv .venv

## Activer l'environnement

Windows: .venv\Scripts\Activate.ps1
Linux: source .venv/bin/activate

## Installer les dependances

pip install -r requirements.txt
