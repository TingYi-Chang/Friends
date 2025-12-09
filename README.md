
# Friends

Friends is a lightweight Ruby on Rails application for managing contacts ("friends").
It provides user authentication, simple CRUD for Friend records, and is built
with modern Rails features (Importmap, Turbo, Stimulus).

## Features

- User authentication via Devise
- Create / Read / Update / Delete friends
- Each friend belongs to a user (multi-user support)
- Uses Importmap, Turbo and Stimulus for a minimal JS toolchain

## Tech stack

- Ruby on Rails (see `Gemfile` — this repo uses Rails ~> 8.1)
- Devise for authentication
- Importmap / Turbo / Stimulus for frontend behavior (no Node build required)
- SQLite3 for development by default

## Prerequisites

- Ruby (use your system manager: `rbenv`, `rvm`, or `chruby`).
- Bundler (`gem install bundler`).
- SQLite3 (or configure another DB in `config/database.yml`).
- Rails credentials: this repository includes `config/credentials.yml.enc` — ensure
	you have the `RAILS_MASTER_KEY` environment variable or `config/credentials/` master key file.

Notes: The precise Ruby version is not declared in the repository; check your local setup
and the `Gemfile` when selecting an interpreter. Importmap means you don't need a Node.js build step for basic development.

## Setup (development)

1. Install gems:

```bash
bundle install
```

2. Create and migrate the database:

```bash
bin/rails db:create db:migrate
```

3. (Optional) Load seeds:

```bash
bin/rails db:seed
```

4. Start the server:

```bash
bin/rails server
# or: rails server -p 3000
```

Open http://localhost:3000 in your browser. You can register a user (Devise) and start adding friends.

## Tests

Run the Rails test suite with:

```bash
bin/rails test
```

System tests use Capybara / Selenium and may require a browser driver installed on your machine.

## Configuration & Environment

- Credentials: ensure `RAILS_MASTER_KEY` is available in development/production environments.
- Database settings live in `config/database.yml`.
- Additional environment configuration can be added to `config/environments/*`.

## Development notes

- The app uses `importmap-rails`, so JS dependencies are managed via `app/javascript` and `config/importmap.rb`.
- There are helper scripts in `bin/` (e.g., `bin/rails`) — prefer them to ensure the correct Ruby environment is used.

## Running in Docker

This repository contains a `Dockerfile`. If you want to run in Docker, build and run a container using typical Rails Docker patterns (build image, run migrations, and start the server). Adjust `DATABASE_URL` and credentials appropriately.

## Deployment

Deploy like a standard Rails application. Ensure you provide production credentials and a production database adapter. If deploying to a platform that requires assets precompilation, run `bin/rails assets:precompile` as part of your deploy pipeline.

## Contributing

- Fork the repo, create a feature branch, add tests, and open a pull request.
- Run `bundle exec rubocop` and the test suite before submitting changes.

## License

This repository does not include an explicit license. Add a `LICENSE` file if you want to specify one (e.g., MIT).

---

If you'd like, I can:

- Add a minimal `CONTRIBUTING.md` and `LICENSE` file
- Add a short developer setup script (Makefile / `bin/setup`)
- Adjust README details if you want more precise Ruby/version/deploy instructions

Tell me which of the above you'd like next, or what details to update.
