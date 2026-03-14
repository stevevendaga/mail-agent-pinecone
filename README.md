# Mail Agent Pinecone

A smart email automation system that leverages AI to send personalized emails using vector database retrieval for contact information.

## Features

- **AI-Powered Email Generation**: Uses OpenAI's GPT-4o model to create personalized emails
- **Vector Database Integration**: Retrieves email addresses from Pinecone vector store
- **Automated Email Sending**: Sends emails through Gmail API
- **Personalization**: Dynamically replaces placeholders with recipient names
- **Intelligent Processing**: Includes subject lines, proper salutations, and professional closings

## Architecture

The system consists of two main workflows:

### Main Workflow - Mail Agent Pinecone
- **Chat Trigger**: Receives incoming messages to initiate email processing
- **AI Agent**: Processes requests and coordinates between tools
- **OpenAI Integration**: Provides language model capabilities
- **Pinecone Vector Store**: Retrieves email addresses from vector database
- **Email Sending Tool**: Calls sub-workflow to send emails

### Sub Workflow - Sub Send Mails Pinecone
- **Workflow Trigger**: Accepts inputs from main workflow
- **AI Agent**: Extracts email parameters (to, subject, message)
- **Gmail Integration**: Sends the actual email via Gmail API

## Setup Requirements

- OpenAI API credentials
- Pinecone API credentials
- Gmail OAuth2 credentials
- Vector index with email data

## How It Works

1. A chat message triggers the workflow
2. The AI agent retrieves email addresses from Pinecone using semantic search
3. An email is composed with personalized content
4. The sub-workflow extracts email parameters and sends via Gmail
5. Both tools are used in sequence: first Pinecone lookup, then email sending

## Use Cases

- Automated customer outreach campaigns
- Personalized notifications
- Follow-up email sequences
- Marketing communications
- Support ticket responses