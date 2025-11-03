# Stack-AWS-CloudFormation
Este repositório foi desenvolvido como parte do desafio da [DIO]

Objetivo
- Implementar uma **Stack** na AWS utilizando o **CloudFormation**;  
- Documentar o processo técnico e as lições aprendidas;  
- Consolidar o uso do **GitHub** como portfólio técnico.
 Tecnologias e Serviços Utilizados
- **AWS CloudFormation**  
- **Amazon EC2** (instância criada pela stack)  
- **AWS Management Console**  
- **YAML / JSON** (para o template de configuração)  
- **GitHub**

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Criação de uma instância EC2 simples
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c02fb55956c7d316
      InstanceType: t2.micro
