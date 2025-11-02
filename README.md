# Santander-Code-Girls-AWS-CloudFormation

# Meu Primeiro Stack com AWS CloudFormation na DIO 🚀

Oi! Esse é o repositório do desafio prático da DIO sobre **CloudFormation**. Aqui eu documentei tudo que fiz, o que aprendi e os perrengues que enfrentei (porque sempre tem um, né?).  
Vou deixar tudo bem explicado pra quem for ler depois (inclusive eu mesmo daqui uns meses kkk).

---

## 📌 Objetivo do Desafio

Criar minha primeira **Stack no AWS CloudFormation** e documentar todo o processo num repositório público no GitHub com:

- Um `README.md` caprichado
- Arquivos do template (YAML)
- Anotações reais do que rolou

---

## 🛠️ Passo a Passo do que eu fiz

### 1. Assisti todas as aulas
> Não pulei nenhuma!  
As vídeo-aulas explicam desde o básico do CloudFormation até como debugar erro de template.

### 2. Criei o template YAML
Criei um arquivo chamado `minha-primeira-stack.yaml` com uma instância EC2 simples + Security Group.

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Minha primeira stack com EC2 e SG - Desafio DIO

Resources:
  MinhaEC2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c55b159cbfafe1f0
      InstanceType: t2.micro
      SecurityGroups:
        - !Ref MeuSecurityGroup
      Tags:
        - Key: Name
          Value: Instancia-DIO-Desafio

  MeuSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Libera SSH e HTTP
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

Outputs:
  InstanciaPublicIP:
    Description: IP público da instância
    Value: !GetAtt MinhaEC2.PublicIp

```

Dica que eu aprendi: sempre use !Ref e !GetAtt direito senão o CloudFormation reclama!


3. Subi a stack pelo Console AWS

Fui em CloudFormation > Create Stack
Fiz upload do .yaml
Dei um nome: desafio-dio-stack
Cliquei em Next, Next, Create...
DEU ERRO NA PRIMEIRA TENTATIVA 

Resource creation cancelled
Causa: AMI errada pra minha região (eu tava no us-east-1 e coloquei uma AMI do sa-east-1)

Corrigido trocando pra ami-0c55b159cbfafe1f0 (Amazon Linux 2 - us-east-1)


4. Stack rodando com sucesso! 
Depois de corrigir, a stack subiu direitinho
E olha o IP que apareceu no output:
<img src="/images/output-ip.png" alt="Output com IP público">

✅ O que aprendi

CloudFormation é tipo um "IaC" (infra como código) – mto bom pra versionar
Erros de template são normais, mas o Events do CloudFormation ajuda demais
