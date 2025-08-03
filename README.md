# 💬 Amazon Lex BankerBot
This project showcases a voice/text chatbot built using **Amazon Lex**, which simulates a basic banking assistant capable of **checking account balances** and **transferring funds between user accounts**. It was built as part of the NextWork AWS Lex project series.

---

## What It Does
- Supports user-friendly conversations for:
  - Checking account balances
  - Transferring funds from one account to another
- Implements **multi-slot logic** with confirmation prompts for safer transactions
- Uses **AWS CloudFormation** to automate chatbot deployment and resource setup
- Handles intent logic using **visual conversation flows** and slot reuse in Lex

---

## Technologies Used
- Amazon Lex V2 (for intent management)
- AWS Lambda (for dynamic responses, optional)
- AWS CloudFormation (for deploying bot and resources)
- IAM Roles & Permissions
- (Optional) Python for Lambda hooks

---

## Features
- `TransferFunds` intent with three slots:
  - `sourceAccountType`
  - `targetAccountType`
  - `transferAmount`
- Reused slot types and clear prompts for user input
- Dynamic confirmation:
  > “So we are transferring $100 from checking to savings. Can I go ahead?”
- CloudFormation YAML template included to deploy entire stack in one go

---

## Setup (Summary)
1. Clone repo and review included CloudFormation template
2. Deploy using AWS Console > CloudFormation > Upload template
3. Update IAM permissions if Lex access errors occur
4. Test chatbot interactions via Lex console

---

## Lessons Learned
- How to reuse slot types in Amazon Lex for advanced dialog control
- How to troubleshoot IAM permission errors for Lex ↔ CloudFormation integration
- How to automate chatbot setup using infrastructure as code

---

## 📸 Screenshots

- **Lex Console (with intents)**  
  <img width="600" alt="Lex Console Screenshot" src="https://github.com/user-attachments/assets/4d6bf4aa-4c12-4c85-b9a0-f183cb71b7cb" />

- **Visual Builder Flow**  
  <img width="850" alt="Visual Builder Screenshot" src="https://github.com/user-attachments/assets/a9ad03d6-0946-4ff4-8370-f023cae1ae4b" />

- **Example Test Chat**  
<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/9aa53966-2a3f-4ac3-b24f-85ec7dcf2d98" width="220" alt="Chat Screenshot 1"/>
  <img src="https://github.com/user-attachments/assets/35c3baba-4b71-4d4b-9048-b9688aa43ccd" width="220" alt="Chat Screenshot 2"/>
</div>



---

## 🔗 Resources
- [Amazon Lex Docs](https://docs.aws.amazon.com/lexv2/)
- [AWS CloudFormation Docs](https://docs.aws.amazon.com/cloudformation/)
- [NextWork Project Guide](https://learn.nextwork.org/projects/aws-ai-lex5)
