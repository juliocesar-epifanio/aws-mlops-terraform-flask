\# Deploy de API de Machine Learning na AWS com Terraform e Docker



\## Sobre o Projeto

Este repositório demonstra uma arquitetura completa de MLOps (Machine Learning Operations). O projeto provisiona uma infraestrutura automatizada na AWS utilizando Terraform para hospedar e servir um modelo preditivo de regressão logística. O modelo, treinado em Python (scikit-learn), é exposto através de uma API construída em Flask e gerenciada por um servidor WSGI Gunicorn, rodando em uma instância EC2.



Toda a execução do IaC (Infrastructure as Code) é feita de forma isolada e reprodutível através de um contêiner Docker.



\## Arquitetura da Solução

A infraestrutura foi desenhada priorizando a segurança e o desacoplamento de componentes:



1\. \*\*Amazon S3:\*\* Atua como repositório de artefatos. O Terraform cria o bucket e faz o upload automático dos arquivos da aplicação (`app.py`, modelo `.pkl`, templates HTML).

2\. \*\*AWS IAM:\*\* Implementação do princípio de menor privilégio. Uma \*IAM Role\* e um \*Instance Profile\* são criados dinamicamente e anexados à EC2, permitindo que a máquina baixe os arquivos do S3 sem a necessidade de chaves de acesso estáticas.

3\. \*\*Amazon EC2:\*\* Instância computacional que atua como servidor web. O script de inicialização (`user\_data`) automatiza a instalação do Python, AWS CLI, download da aplicação do S3 e inicialização do servidor Gunicorn em \*background\*.

4\. \*\*Security Groups:\*\* Liberação estrita das portas essenciais (80 para HTTP, 5000 para a API Flask, e 22 para SSH).



\## Tecnologias Empregadas

\* \*\*Cloud \& IaC:\*\* AWS (EC2, S3, IAM, SG) e Terraform.

\* \*\*Ambiente:\*\* Docker (Ubuntu base image).

\* \*\*Machine Learning \& Backend:\*\* Python, scikit-learn, joblib, Flask, Gunicorn.

\* \*\*Automação:\*\* Bash Scripting.



\## Estrutura de Diretórios

\* `Dockerfile`: Imagem de execução com Terraform 1.6.5 e AWS CLI.

\* `main.tf` / `outputs.tf`: Declaração dos recursos da AWS e captura de outputs (DNS Público da EC2).

\* `upload\_to\_s3.sh`: Script acionado via `local-exec` pelo Terraform para sincronizar os artefatos com o S3.

\* `/dsa\_ml\_app`: Diretório contendo a aplicação Python, o modelo treinado (`modelo\_dsa\_treinado.pkl`) e o front-end web (`index.html`).



\## Instruções de Execução



\### 1. Preparação do Ambiente

Construa a imagem Docker a partir do repositório clonado:

```bash

docker build -t terraform-mlops-env .

