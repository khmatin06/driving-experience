# 🚗 Supervised Driving Log

A web-based application for tracking and managing supervised driving experiences. This system allows learner drivers to log their driving sessions, track progress, and analyze their experience across different conditions.

## Features

### 📊 Dashboard
- Quick overview of driving statistics
- Total driving sessions and kilometers traveled
- Average kilometers per session
- Recent driving experiences

### ✍️ Experience Management
- Log new driving experiences with detailed information
- Edit and update existing records
- Delete driving sessions
- Track date, time, duration, and distance

### 📋 Summary View
- Comprehensive table of all driving experiences
- Interactive DataTables with search and sorting
- Visual progress chart showing cumulative kilometers
- Export and print functionality

### 📈 Statistics & Analytics
- Weather conditions analysis
- Traffic density statistics
- Road type distribution
- Surface quality breakdown
- Interactive charts using Chart.js

### 🔐 User Authentication
- Secure registration and login system
- Password hashing for security
- Session management
- User-specific data isolation

## Technologies Used

- **Backend**: PHP 7.4+
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Libraries**:
  - jQuery & jQuery UI (datepicker)
  - DataTables (table features)
  - Chart.js (data visualization)
- **Architecture**: Object-Oriented PHP with MVC-inspired structure

## Design

- **Color Scheme**: Modern gray theme with neutral tones
- **Layout**: Fixed left sidebar navigation
- **Responsive**: Mobile-friendly design with breakpoints
- **UI Components**: Cards, badges, alerts, and interactive tables

## Project Structure

```
Backend Project Metin/
├── index.php                 # Dashboard/Home page
├── login.php                 # User login
├── register.php              # User registration
├── logout.php                # Logout handler
├── assets/
│   ├── css/
│   │   └── style.css        # Main stylesheet
│   ├── images/              # Image assets
│   └── js/
│       ├── form-validation.js    # Form validation
│       └── table-features.js     # DataTables setup
├── database/
│   ├── database.sql         # Main database schema
│   └── database_users.sql   # User table schema
├── includes/
│   ├── config.example.php   # Configuration template
│   ├── config.php           # Database configuration
│   ├── functions.php        # Helper functions
│   └── classes/
│       ├── BaseModel.php    # Base model class
│       ├── Database.php     # Database connection
│       ├── DrivingExperience.php
│       ├── Models.php       # Additional models
│       └── User.php         # User authentication
└── pages/
    ├── add-experience.php   # Add new driving session
    ├── edit-experience.php  # Edit existing session
    ├── delete-experience.php
    ├── process-experience.php
    ├── update-experience.php
    ├── summary.php          # View all experiences
    └── statistics.php       # Analytics dashboard
```

## Installation

### Prerequisites
- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- phpMyAdmin (optional)

### Setup Instructions

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd "Backend Project Metin"
   ```

2. **Create the database**
   - Open phpMyAdmin or MySQL client
   - Create a new database (e.g., `driving_log`)
   - Import the SQL files:
     ```bash
     mysql -u username -p driving_log < database/database.sql
     mysql -u username -p driving_log < database/database_users.sql
     ```

3. **Configure database connection**
   - Copy `includes/config.example.php` to `includes/config.php`
   - Update the database credentials:
     ```php
     define('DB_HOST', 'localhost');
     define('DB_NAME', 'driving_log');
     define('DB_USER', 'your_username');
     define('DB_PASS', 'your_password');
     ```

4. **Set up web server**
   - Point your web server document root to the project folder
   - Ensure PHP is properly configured
   - Make sure `mod_rewrite` is enabled (if using Apache)

5. **Access the application**
   - Open your browser and navigate to `http://localhost/`
   - Register a new account
   - Start logging your driving experiences!

## Usage

### Getting Started
1. **Register**: Create a new account with username, email, and password
2. **Login**: Access your dashboard
3. **Add Experience**: Click "Add Experience" to log a new driving session
4. **View Summary**: See all your recorded experiences in a sortable table
5. **Check Statistics**: Analyze your driving patterns with visual charts

### Logging a Driving Experience
- Select the date and time of your drive
- Enter kilometers traveled and duration
- Choose weather conditions, traffic density, road type, and surface quality
- Add optional notes about the experience
- Submit to save

## Database Schema

### Main Tables
- **users**: User accounts and authentication
- **driving_experiences**: Logged driving sessions
- **weather_conditions**: Weather types (Sunny, Rainy, etc.)
- **traffic_density**: Traffic levels (Light, Moderate, Heavy)
- **road_types**: Road categories (Highway, City, Rural, etc.)
- **surface_quality**: Road surface conditions (Excellent, Good, Fair, Poor)

## Security Features

- Password hashing using PHP's password_hash()
- SQL injection prevention with prepared statements
- XSS protection with input sanitization
- Session-based authentication
- User data isolation (users can only see their own data)

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers

## Contributing

This is an educational project. Feel free to fork and modify for your own use.

## License

This project is created for educational purposes.

## Author

Created as a backend development project - 2025

---

**Note**: Remember to keep your `config.php` file secure and never commit it to public repositories. Always use `config.example.php` as a template.
