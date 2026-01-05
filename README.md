# Home Library Management

A Ruby on Rails full-stack application for managing your personal library collection.

## Features

- Modern, responsive welcome page
- Clean and intuitive UI design
- Built with Rails 7.1.6
- SQLite database for easy setup
- Turbo and Stimulus for modern frontend interactions

## Prerequisites

- Ruby 2.7.0 or higher
- Rails 7.1.6
- SQLite3

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   bundle config set --local path 'vendor/bundle'
   bundle install
   ```

3. Create the database:
   ```bash
   bin/rails db:create
   bin/rails db:migrate
   ```

## Running the Application

Start the Rails server:
```bash
bin/rails server
```

The application will be available at `http://localhost:3000`

## Project Structure

- `app/controllers/welcome_controller.rb` - Welcome page controller
- `app/views/welcome/index.html.erb` - Welcome page view with styling
- `config/routes.rb` - Application routes configuration

## Development

- Ruby version: 2.7.3+
- Rails version: 7.1.6
- Database: SQLite3
- Asset pipeline: Sprockets
- JavaScript: Importmap, Turbo, Stimulus

## Testing

Run the test suite:
```bash
bin/rails test
```

## Next Steps

This boilerplate provides a solid foundation for building your library management features:
- Add book model and database schema
- Create CRUD operations for books
- Implement user authentication
- Add search and filtering capabilities
- Build reading progress tracking

## License

This project is available as open source.
