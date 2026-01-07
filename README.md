# RAG
This is a minimal implementation of the RAG model for question answering.

## Requirments
 - python = 3.10
1) create new environment using the following commands :
'''bash
$ conda create -n mini-rag python=3.10
$ conda activate mini-rag
'''
2) optional : setup your command line interface
'''bash
 export PS1='\[\033[01;34m\]\u@\h:\w\n\[\033[00m\]\$ '
'''
3) download miniconda
'''bash
 cd ~
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod +x Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
 ~/miniconda3/bin/conda init
'''
4) install requirments
''bash
cd /mnt/c/Users/Infotech/RAG
conda activate mini-rag
pip install -r Requirments.txt
'''
5) update changes in git locally 
Ctrl + Shift + G: source control 
commit:Update requirements and README with latest changes
'''bash
git config --global user.email "mernahany00@gmail.com"
git config --global user.name "mernaahany"
git push origin rag
'''

