# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This is a Phoenix web application (version 1.8) written in Elixir. The main application code is located in the `app/` directory.

### Key Directories
- `app/lib/app/` - Core application modules
- `app/lib/app_web/` - Web interface (controllers, LiveViews, components)
- `app/assets/` - Frontend assets (JavaScript, CSS)
- `app/test/` - Test files
- `app/config/` - Application configuration

## Development Commands

### Setup and Development
- `mix setup` - Install and setup dependencies 
- `mix phx.server` - Start Phoenix server
- `iex -S mix phx.server` - Start server in interactive Elixir shell

### Quality Assurance
- `mix precommit` - Run all pre-commit checks (compile with warnings as errors, unlock unused deps, format, test)
- `mix test` - Run tests
- `mix test test/path/to/specific_test.exs` - Run specific test file
- `mix test --failed` - Run previously failed tests

### Assets
- `mix assets.setup` - Setup asset tools (Tailwind, ESBuild)
- `mix assets.build` - Build assets for development
- `mix assets.deploy` - Build and minify assets for production

## Architecture Notes

### Web Layer Structure
- Uses Phoenix 1.8 with LiveView for interactive components
- `AppWeb` module provides common functionality via `use AppWeb, :controller`, `use AppWeb, :live_view`, etc.
- `AppWeb.Layouts` module is aliased globally for layout components
- Core UI components are in `AppWeb.CoreComponents` and imported globally

### Key Dependencies
- **HTTP Client**: Uses `:req` library for HTTP requests (avoid `:httpoison`, `:tesla`, `:httpc`)
- **Frontend**: Tailwind CSS + ESBuild + Heroicons
- **Email**: Swoosh for email delivery

### Application Module Structure
- Main app: `App.Application`
- Web interface: `AppWeb` (controllers, LiveViews, components)
- Router: `AppWeb.Router` with basic browser and API pipelines

## Development Server
- Runs on `localhost:4000` by default
- LiveDashboard available at `/dev/dashboard` in development
- Swoosh mailbox preview at `/dev/mailbox` in development

## Important Guidelines

This project includes comprehensive development guidelines in `app/AGENTS.md` covering:
- Phoenix 1.8 specific patterns and components
- Elixir language conventions and best practices  
- LiveView implementation patterns
- Form handling and validation
- Testing approaches with `Phoenix.LiveViewTest`

Always refer to `app/AGENTS.md` for detailed coding standards and patterns specific to this Phoenix application.