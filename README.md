# JobZee - Job Finder Platform Frontend

A modern React-based frontend application for a comprehensive job platform that connects employers with job seekers. This application provides a user-friendly interface for job posting, job searching, application management, and professional blogging.

## 🚀 Features

### For Job Seekers
- **User Authentication**: Secure registration and login system
- **Job Search**: Browse and search through available job listings
- **Job Applications**: Apply for jobs with resume upload and cover letter
- **Application Management**: Track and manage submitted applications
- **Profile Management**: Manage personal information and preferences

### For Employers
- **Job Posting**: Create and publish job listings
- **Application Review**: View and manage received applications
- **Resume Viewing**: Access applicant resumes and details
- **Job Management**: Edit, update, or remove job postings

### Additional Features
- **Technology Blog**: Read and publish technology-related articles
- **Responsive Design**: Optimized for desktop and mobile devices
- **Real-time Notifications**: Toast notifications for user actions
- **Secure File Upload**: Resume upload with multiple format support
- **Route Protection**: Role-based access control

## 🛠️ Technologies Used

- **Frontend Framework**: React 18.2.0
- **Build Tool**: Vite 5.0.8
- **Routing**: React Router DOM 6.21.1
- **HTTP Client**: Axios 1.6.5
- **UI Components**: React Icons 4.12.0
- **Notifications**: React Hot Toast 2.4.1
- **Styling**: CSS3 with custom stylesheets
- **State Management**: React Context API
- **Code Quality**: ESLint with React plugins
- **Containerization**: Docker with Nginx

## 📁 Project Structure

```
src/
├── components/
│   ├── Application/          # Application-related components
│   │   ├── Application.jsx   # Job application form
│   │   ├── MyApplications.jsx # Application management
│   │   └── ResumeModal.jsx   # Resume viewer modal
│   ├── Auth/                 # Authentication components
│   │   ├── Login.jsx         # Login form
│   │   └── Register.jsx      # Registration form
│   ├── Blog/                 # Blog-related components
│   │   ├── Blogs.jsx         # Blog listing
│   │   ├── BlogDetails.jsx   # Individual blog view
│   │   └── PostBlog.jsx      # Blog creation form
│   ├── Home/                 # Homepage components
│   │   ├── Home.jsx          # Main homepage
│   │   ├── HeroSection.jsx   # Hero banner
│   │   ├── HowItWorks.jsx    # Feature explanation
│   │   ├── PopularCategories.jsx
│   │   └── PopularCompanies.jsx
│   ├── Job/                  # Job-related components
│   │   ├── Jobs.jsx          # Job listings
│   │   ├── JobDetails.jsx    # Individual job view
│   │   ├── MyJobs.jsx        # Employer job management
│   │   └── PostJob.jsx       # Job creation form
│   ├── Layout/               # Layout components
│   │   ├── Navbar.jsx        # Navigation bar
│   │   └── Footer.jsx        # Page footer
│   └── NotFound/             # 404 error page
│       └── NotFound.jsx
├── App.jsx                   # Main application component
├── App.css                   # Global styles
└── main.jsx                  # Application entry point
```

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager
- Backend API server running on `http://localhost:4000`

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Chanuth-silva10/job-founder-microservices-frontend-project-app.git
   cd job-founder-microservices-frontend-project-app
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **Open your browser and navigate to:**
   ```
   http://localhost:5173
   ```

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

## 🐳 Docker Deployment

### Building and Running with Docker

1. **Build the Docker image:**
   ```bash
   docker build -t jobzee-frontend .
   ```

2. **Run the container:**
   ```bash
   docker run -p 5173:5173 jobzee-frontend
   ```

The application will be available at `http://localhost:5173`

### Docker Configuration
- **Base Image**: `node:alpine3.18` for building
- **Production Image**: `nginx:1.23-alpine` for serving
- **Port**: 5173 (exposed)
- **Build Process**: Multi-stage build for optimized production image

## 🔗 API Integration

The frontend communicates with a backend API server. Ensure the following endpoints are available:

- **Authentication**: `POST /user/login`, `POST /user/register`, `GET /user/getuser`
- **Jobs**: `GET /job/getall`, `GET /job/:id`, `POST /job/post`
- **Applications**: `POST /application/post`, `GET /application/employer/:id`, `DELETE /application/delete/:id`
- **Blogs**: `GET /blog/getall`, `GET /blog/:id`, `POST /blog/post`

## 🔐 User Roles

### Job Seeker
- Register and login as a job seeker
- Browse and search job listings
- Apply for jobs with resume upload
- Manage submitted applications
- Read technology blogs

### Employer
- Register and login as an employer
- Post new job listings
- Manage posted jobs
- Review job applications
- View applicant resumes

## 📱 Responsive Design

The application is fully responsive and optimized for:
- Desktop computers (1200px+)
- Tablets (768px - 1199px)
- Mobile devices (320px - 767px)

## 🎨 UI/UX Features

- Clean and modern interface design
- Intuitive navigation with role-based menus
- Toast notifications for user feedback
- Modal dialogs for enhanced user experience
- Loading states and error handling
- Accessible form inputs with proper validation

## 🔒 Security Features

- Protected routes based on authentication status
- Role-based access control
- Secure cookie handling for authentication
- CSRF protection through credentials
- Input validation and sanitization

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 👥 Authors

- **Chanuth Silva** - [Chanuth-silva10](https://github.com/Chanuth-silva10)

---

**Note**: Make sure to have the backend microservices running before starting the frontend application for full functionality.
