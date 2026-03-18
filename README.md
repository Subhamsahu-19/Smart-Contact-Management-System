# 🌟 Smart Contact Manager

A comprehensive, modern contact management web application built with Spring Boot and featuring a responsive frontend with advanced functionality.

## ✨ Features

### 🔐 Authentication & User Management
- **User Registration & Login**: Secure user authentication system
- **User-specific Contacts**: Each user manages their own contacts independently
- **Session Management**: Persistent login sessions with local storage

### 📱 Contact Management
- **Full CRUD Operations**: Create, Read, Update, and Delete contacts
- **Rich Contact Fields**:
  - Name (required, 2-100 characters)
  - Email (required, unique per user, validated format)
  - Phone Number (required, international format support)
  - Address (optional, up to 500 characters)
  - Notes (optional, up to 1000 characters)
  - **Photo Support** (optional, up to 10MB)

### 🔍 Advanced Search & Filtering
- **Real-time Search**: Search across name, email, and phone number
- **Debounced Input**: Optimized search performance
- **Multiple Search Methods**: By name, email, or phone number

### 📊 Data Export & Download
- **Multiple Formats**:
  - **CSV Export**: Standard spreadsheet format
  - **JSON Export**: API-friendly format
  - **VCF Export**: vCard format for mobile devices
- **User-specific Data**: Only exports contacts belonging to the logged-in user

### 🎨 Modern UI/UX Features
- **Theme Toggle**: Switch between light and dark themes
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Interactive Elements**: Hover effects, smooth transitions, and visual feedback
- **Modern Styling**: Clean, professional interface with gradient backgrounds

### 🚀 Technical Features
- **RESTful API**: Well-structured backend with proper HTTP methods
- **Data Validation**: Comprehensive input validation with user-friendly error messages
- **Pagination Support**: Efficient handling of large contact lists
- **Security**: Spring Security integration with CORS support
- **Database**: H2 in-memory database with automatic schema generation

## 🛠️ Technology Stack

### Backend
- **Spring Boot 3.5.5**: Modern Java framework
- **Spring Data JPA**: Database abstraction layer
- **Spring Security**: Authentication and authorization
- **H2 Database**: In-memory database for development
- **Maven**: Build and dependency management
- **Java 17**: Latest LTS Java version

### Frontend
- **Vanilla JavaScript**: No framework dependencies
- **CSS3 with CSS Variables**: Dynamic theming support
- **Font Awesome**: Professional icon library
- **Responsive Grid Layout**: CSS Grid for modern layouts

### Development Tools
- **VS Code Integration**: Complete IDE configuration
- **Maven Wrapper**: Consistent build environment
- **Hot Reload**: Spring Boot DevTools for rapid development

## 🚀 Getting Started

### Prerequisites
- **Java 17** or higher
- **Maven** (or use included Maven wrapper)
- **Modern Web Browser** (Chrome, Firefox, Safari, Edge)

### Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd smart-contact-manager
   ```

2. **Run the Application**
   ```bash
   # Using Maven wrapper (recommended)
   .\mvnw.cmd spring-boot:run
   
   # Or using Maven directly
   mvn spring-boot:run
   ```

3. **Access the Application**
   - **Main Application**: http://localhost:8080
   - **Basic Contacts**: http://localhost:8080/contacts
   - **Enhanced Contacts**: http://localhost:8080/contacts-enhanced
   - **H2 Database Console**: http://localhost:8080/h2-console

### Default Credentials
- **Username**: `demo`
- **Password**: `demo123`

## 📱 Usage Guide

### 1. Getting Started
1. Navigate to the application URL
2. Login with demo credentials or register a new account
3. Start managing your contacts!

### 2. Managing Contacts
- **Add Contact**: Click "Add Contact" button
- **Edit Contact**: Click "Edit" button on any contact card
- **Delete Contact**: Click "Delete" button (with confirmation)
- **Search**: Use the search bar to find specific contacts

### 3. Theme Switching
- Click the moon/sun icon in the top-right corner
- Theme preference is saved in local storage
- Supports light and dark themes

### 4. Exporting Contacts
- **CSV**: Download contacts in spreadsheet format
- **JSON**: Download contacts in API format
- **VCF**: Download contacts for mobile devices

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `GET /api/auth/me` - Get current user info

### Contacts
- `GET /api/contacts` - Get all contacts (paginated)
- `POST /api/contacts` - Create new contact
- `GET /api/contacts/{id}` - Get contact by ID
- `PUT /api/contacts/{id}` - Update contact
- `DELETE /api/contacts/{id}` - Delete contact
- `GET /api/contacts/search?q={term}` - Search contacts

### Export
- `GET /api/contacts/export/csv` - Export to CSV
- `GET /api/contacts/export/json` - Export to JSON
- `GET /api/contacts/export/vcf` - Export to VCF

## 🎯 Key Features in Detail

### Theme Toggle System
- **CSS Variables**: Dynamic color scheme switching
- **Local Storage**: Remembers user preference
- **Smooth Transitions**: Animated theme changes
- **Icon Updates**: Dynamic icon changes (moon/sun)

### Photo Management
- **File Upload**: Support for image files
- **Size Validation**: Maximum 10MB file size
- **Format Support**: Common image formats (JPEG, PNG, GIF)
- **Database Storage**: Binary storage with content type tracking

### Export Functionality
- **CSV Format**: Standard spreadsheet compatibility
- **JSON Format**: API and development friendly
- **VCF Format**: Mobile contact import support
- **User Isolation**: Only exports user's own contacts

## 🏗️ Project Structure

```
smart-contact-manager/
├── src/
│   ├── main/
│   │   ├── java/com/example/demo/
│   │   │   ├── config/           # Configuration classes
│   │   │   ├── controller/       # REST API controllers
│   │   │   ├── dto/             # Data Transfer Objects
│   │   │   ├── entity/          # JPA entities
│   │   │   ├── repository/      # Data access layer
│   │   │   ├── service/         # Business logic
│   │   │   └── DemoApplication.java
│   │   └── resources/
│   │       ├── templates/       # Thymeleaf templates
│   │       ├── static/          # Static resources
│   │       └── application.properties
├── .vscode/                     # VS Code configuration
├── pom.xml                      # Maven configuration
└── README.md                    # This file
```

## 🔒 Security Features

- **Spring Security**: Comprehensive security framework
- **Password Encryption**: BCrypt password hashing
- **CORS Configuration**: Cross-origin resource sharing
- **User Isolation**: Contacts are user-specific
- **Input Validation**: Server-side validation for all inputs

## 🚀 Deployment

### Development
```bash
mvn spring-boot:run
```

### Production
```bash
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

### Docker (Future Enhancement)
```dockerfile
FROM openjdk:17-jdk-slim
COPY target/demo-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

## 🧪 Testing

### Manual Testing
1. Start the application
2. Navigate to http://localhost:8080/contacts-enhanced
3. Test all CRUD operations
4. Verify theme switching
5. Test export functionality
6. Verify responsive design on different screen sizes

### API Testing
Use tools like Postman or curl to test the REST endpoints:
```bash
# Test login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"demo","password":"demo123"}'
```

## 🔮 Future Enhancements

- **Photo Management UI**: Enhanced photo upload and preview
- **Contact Categories**: Group contacts by type or relationship
- **Import Functionality**: Bulk contact import from various formats
- **Advanced Search**: Filters, sorting, and saved searches
- **Mobile App**: React Native or Flutter mobile application
- **Cloud Storage**: Photo storage in cloud services
- **Real-time Updates**: WebSocket support for live updates
- **Advanced Analytics**: Contact interaction tracking

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

If you encounter any issues or have questions:
1. Check the troubleshooting section below
2. Review the application logs
3. Create an issue in the repository
4. Contact the development team

## 🔧 Troubleshooting

### Common Issues

#### Application Won't Start
- Ensure Java 17+ is installed: `java -version`
- Check if port 8080 is available
- Verify Maven installation: `mvn -version`

#### Database Issues
- H2 console: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:contactdb`
- Username: `sa`
- Password: `password`

#### Frontend Issues
- Clear browser cache and local storage
- Check browser console for JavaScript errors
- Verify all static resources are loading

#### Build Issues
- Clean and rebuild: `mvn clean compile`
- Update Maven: `mvn -version`
- Check Java version compatibility

## 🎉 Conclusion

The Smart Contact Manager is a feature-rich, modern web application that demonstrates best practices in:
- **Spring Boot Development**: Modern Java backend development
- **Frontend Design**: Responsive, accessible user interfaces
- **Security Implementation**: Proper authentication and authorization
- **Data Management**: Efficient CRUD operations with validation
- **User Experience**: Intuitive design with theme customization
- **Export Functionality**: Multiple format support for data portability

This application serves as an excellent foundation for building production-ready contact management systems and can be extended with additional features as needed.
