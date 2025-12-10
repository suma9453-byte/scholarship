# Scholarship Management System

A comprehensive Django-based web application for managing scholarship applications, built with Bootstrap 5 for a modern and responsive user interface.

## Features

### 🎓 Student Features
- **Student Registration**: Complete registration form with academic and personal information
- **Student Login**: Secure authentication system
- **Dashboard**: View application status and personal information
- **Scholarship Application**: Apply for available scholarships with document uploads
- **Application Tracking**: Real-time status updates

### 👨‍💼 Admin Features
- **Admin Login**: Secure admin authentication
- **Admin Dashboard**: Comprehensive overview of all applications
- **Application Review**: Approve or reject applications with notes
- **Filtering & Search**: Filter applications by status and search by student details
- **CSV Export**: Export application data for reporting
- **Statistics**: View application statistics and metrics

### 🔧 Technical Features
- **Bootstrap 5 UI**: Modern, responsive design
- **File Upload**: Support for transcripts, recommendation letters, and financial documents
- **Session Management**: Secure login/logout functionality
- **Admin Interface**: Django admin integration
- **Media Handling**: Proper file storage and serving

## Project Structure

```
scholarship_project/
├── scholarship_project/          # Main project settings
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── students/                     # Student app
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
├── applications/                 # Applications app
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── admin.py
│   └── management/
│       └── commands/
│           └── populate_data.py
├── admins/                       # Admin app
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   ├── urls.py
│   └── admin.py
├── templates/                    # HTML templates
│   ├── base.html
│   ├── home.html
│   ├── students/
│   │   ├── register.html
│   │   ├── login.html
│   │   ├── dashboard.html
│   │   └── apply_scholarship.html
│   └── admins/
│       ├── login.html
│       ├── dashboard.html
│       ├── approve_application.html
│       └── reject_application.html
├── media/                        # File uploads
│   └── uploads/
│       ├── transcripts/
│       ├── recommendations/
│       └── financial/
├── static/                       # Static files
├── manage.py
└── README.md
```

## Installation & Setup

### Prerequisites
- Python 3.8 or higher
- Django 5.2 or higher
- pip (Python package installer)

### Step 1: Clone or Download
```bash
# If you have the project files, navigate to the directory
cd scholarship_project
```

### Step 2: Install Dependencies
```bash
# Install Django (if not already installed)
pip install django

# Or install from requirements.txt if available
pip install -r requirements.txt
```

### Step 3: Database Setup
```bash
# Apply migrations
python manage.py migrate

# Create sample data (optional)
python manage.py populate_data
```

### Step 4: Run the Development Server
```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## Usage Guide

### For Students

1. **Registration**
   - Visit the home page
   - Click "Student Registration"
   - Fill out the complete registration form
   - Submit to create your account

2. **Login**
   - Use your username and password to log in
   - Access your personal dashboard

3. **Apply for Scholarships**
   - From your dashboard, click "Apply for Scholarship"
   - Select an available scholarship
   - Fill out the application form
   - Upload required documents
   - Submit your application

4. **Track Applications**
   - View all your applications on the dashboard
   - Check status updates
   - View admin feedback

### For Administrators

1. **Admin Login**
   - Visit the admin login page
   - Use admin credentials to log in

2. **Review Applications**
   - View all applications on the dashboard
   - Use filters to find specific applications
   - Click on applications to view details

3. **Approve/Reject Applications**
   - Click "Approve" or "Reject" buttons
   - Add admin notes explaining your decision
   - Submit your decision

4. **Export Data**
   - Use the "Export CSV" button to download application data
   - Filter data before exporting if needed

## Sample Accounts

After running `python manage.py populate_data`, you can use these accounts:

### Admin Account
- **Username**: `admin`
- **Password**: `admin123`
- **Access**: Admin dashboard, application review

### Student Account
- **Username**: `student`
- **Password**: `student123`
- **Access**: Student dashboard, scholarship applications

## Models

### Student Model
- User profile with academic information
- Student ID, course, year of study, GPA
- Contact information and address

### Scholarship Model
- Scholarship details and eligibility criteria
- Application deadlines and maximum applicants
- Active/inactive status management

### Application Model
- Links students to scholarships
- Application content (motivation letter, financial need, etc.)
- Supporting documents (transcripts, recommendations)
- Admin review status and notes

### AdminProfile Model
- Admin user profiles with employee information
- Department and contact details

## File Uploads

The system supports file uploads for:
- **Transcripts**: Academic transcripts (PDF, DOC, DOCX)
- **Recommendation Letters**: Letters from professors/advisors
- **Financial Documents**: Supporting financial information

Files are stored in the `media/uploads/` directory with organized subdirectories.

## Security Features

- **Authentication**: Secure login/logout system
- **Authorization**: Role-based access control
- **File Validation**: File type and size validation
- **CSRF Protection**: Django's built-in CSRF protection
- **Session Management**: Secure session handling

## Customization

### Adding New Scholarships
1. Use Django admin interface at `/admin/`
2. Or create a management command to add scholarships programmatically

### Modifying Application Fields
1. Update the `Application` model in `applications/models.py`
2. Update the form in `applications/forms.py`
3. Update the templates accordingly
4. Create and run migrations

### Styling Changes
- Modify `templates/base.html` for global styles
- Update individual templates for specific changes
- Bootstrap 5 classes are used throughout

## Troubleshooting

### Common Issues

1. **Static Files Not Loading**
   - Ensure `static/` directory exists
   - Run `python manage.py collectstatic` in production

2. **File Upload Issues**
   - Check `media/` directory permissions
   - Verify `MEDIA_ROOT` and `MEDIA_URL` settings

3. **Database Errors**
   - Run `python manage.py migrate` to apply migrations
   - Check database configuration in `settings.py`

4. **Template Not Found**
   - Verify template paths in `settings.py`
   - Check template file locations

## Production Deployment

For production deployment:

1. **Settings Changes**
   - Set `DEBUG = False`
   - Configure `ALLOWED_HOSTS`
   - Use a production database (PostgreSQL, MySQL)
   - Set up proper static file serving

2. **Security**
   - Change default secret key
   - Use HTTPS
   - Configure proper file permissions

3. **Performance**
   - Use a production WSGI server (Gunicorn, uWSGI)
   - Set up reverse proxy (Nginx)
   - Configure caching

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the MIT License.

## Support

For support and questions:
- Check the Django documentation
- Review the code comments
- Create an issue in the repository

---

**Happy Scholarship Management! 🎓**
