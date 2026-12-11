# Event Ticket Booking System

A full-stack event ticket booking application built as an Incubyte TDD Kata. The system is designed around reliable ticket inventory, authenticated access, and maintainable backend architecture.

## Technology Stack

- **Backend:** Python, FastAPI
- **Frontend:** React, TypeScript, Tailwind CSS
- **Database:** PostgreSQL
- **Cache and request controls:** Redis
- **Persistence:** SQLAlchemy 2.x and Alembic
- **Testing:** Pytest and HTTPX
- **Local development:** Docker Compose

## Architecture

The application will begin as a modular monolith with clearly separated authentication, events, bookings, and inventory responsibilities. PostgreSQL will remain the source of truth for ticket inventory and booking records. Booking and cancellation operations will use database transactions and concurrency-safe inventory updates.

## Development Approach

Development will proceed in small, reviewable increments. Backend functionality will follow the Red-Green-Refactor test-driven development cycle. Each commit should represent a meaningful change and use a descriptive message.

## Project Status

Repository foundation initialized. Application features have not yet been implemented.

## My AI Usage

ChatGPT was used during the initial planning and repository-foundation stage to discuss the problem statement, compare architectural options, and prepare the initial project structure and documentation. Architectural decisions were reviewed and selected by the project author.

AI assistance will be documented transparently as the project progresses. AI-assisted commits will include the required co-author trailer. Complete, unedited AI conversation exports for this assessment must be maintained in the `prompts/` directory, with only permitted redactions for credentials, personal information, and local file paths.

## Local Setup

Setup instructions will be added as the backend and frontend foundations are implemented.
