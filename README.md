# RAG
This is a minimal implementation of the RAG model for question answering.

## Requirements
 - python = 3.10

## Environment Setup
 ### Install python using Miniconda 
 1. Download Miniconda
```bash
 cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod +x Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
 ~/miniconda3/bin/conda init
```
2. Create new environment using the following commands :
```bash
$ conda create -n mini-rag python=3.10
```
3. Activate  the environment
```bash
$ conda activate mini-rag
```

## Optional : Setup your command line interface
```bash
export PS1='\[\033[01;34m\]\u@\h:\w\n\[\033[00m\]\$ '
```

## Installation

### install required packages

```bash
pip install -r Requirments.txt
```
## Development Notes

### Update changes in git locally 
- Ctrl + Shift + G: source control 
- commit: Update requirements and README with latest changes
```bash
git config --global user.email "mernahany00@gmail.com"
git config --global user.name "mernaahany"
git push origin rag
```

## Setup the environment variables 
```bash
cp .env.example .env
```
set your environment variables in the .env file like "OPEN_AI_KEY" value.


