# Arabic Teacher Mobile App

A React Native mobile application for managing Arabic language teaching, converted from the original MERN web application. This app allows teachers to manage students, lessons, assignments, and classes, while students can view their assignments, classes, and lessons.

## Features

### Teacher/Admin Features
- **Dashboard:** View key statistics (total students, active students, lessons, pending assignments)
- **Student Management:** View, add, and delete students
- **Lesson Management:** Create and view lessons
- **Assignment Management:** Create assignments and grade student work
- **Profile Management:** View profile and logout

### Student Features
- **Dashboard:** View personal statistics and upcoming classes
- **Assignments:** View assigned homework with grades and feedback
- **Classes:** View scheduled classes with dates and times
- **Lessons:** View available lessons for their learning level
- **Profile Management:** View profile information and logout

## Technology Stack

- **Framework:** React Native with Expo
- **Navigation:** Expo Router
- **State Management:** Zustand
- **API Client:** Axios
- **Storage:** AsyncStorage
- **UI Components:** React Native built-in components + Expo Vector Icons
- **Language:** TypeScript

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- The backend server running on `http://localhost:3001`

## Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd ArabicTeacherMobile
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure the API endpoint:**
   - Open `api/client.ts`
   - Update `API_BASE_URL` if your backend is running on a different address:
     ```typescript
     const API_BASE_URL = 'http://your-backend-url:3001/api';
     ```

## Running the App

### Development Mode

**For Web:**
```bash
npm run web
```

**For Android (requires Android emulator or device):**
```bash
npm run android
```

**For iOS (macOS only, requires Xcode):**
```bash
npm run ios
```

**Start Expo development server:**
```bash
npm start
```

## Backend Setup

The app requires the backend server to be running. Make sure your MERN backend is set up:

1. Navigate to the backend directory
2. Install dependencies: `npm install`
3. Start the server: `npm run server`
4. The server should be running on `http://localhost:3001`

## API Endpoints

The app connects to the following backend endpoints:

### Authentication
- `POST /api/login` - Teacher/Admin login
- `POST /api/student/login` - Student login

### Students (Teacher only)
- `GET /api/students` - Get all students
- `POST /api/students` - Create a new student
- `PUT /api/students/:id` - Update a student
- `DELETE /api/students/:id` - Delete a student

### Lessons
- `GET /api/lessons` - Get all lessons (Teacher)
- `GET /api/student/lessons` - Get lessons for student's level
- `POST /api/lessons` - Create a new lesson (Teacher)

### Assignments
- `GET /api/assignments` - Get all assignments (Teacher)
- `GET /api/student/assignments` - Get student's assignments
- `POST /api/assignments` - Create an assignment (Teacher)
- `PUT /api/assignments/:id` - Update assignment grade/feedback (Teacher)

### Dashboard
- `GET /api/dashboard/stats` - Get teacher dashboard statistics
- `GET /api/student/dashboard` - Get student dashboard data

## Demo Credentials

### Teacher/Admin
- **Email:** admin@arabicteacher.com
- **Password:** admin123

### Student
- **Email:** student@example.com
- **Password:** student123

## Project Structure

```
ArabicTeacherMobile/
├── app/
│   ├── (teacher)/              # Teacher/Admin screens
│   │   ├── _layout.tsx         # Teacher navigation layout
│   │   ├── index.tsx           # Dashboard
│   │   ├── students.tsx        # Student management
│   │   ├── lessons.tsx         # Lesson management
│   │   ├── assignments.tsx     # Assignment management
│   │   ├── profile.tsx         # Profile screen
│   │   ├── add-student.tsx     # Add student form
│   │   ├── add-lesson.tsx      # Add lesson form
│   │   └── add-assignment.tsx  # Add assignment form
│   ├── (student)/              # Student screens
│   │   ├── _layout.tsx         # Student navigation layout
│   │   ├── index.tsx           # Dashboard
│   │   ├── assignments.tsx     # View assignments
│   │   ├── classes.tsx         # View classes
│   │   ├── lessons.tsx         # View lessons
│   │   └── profile.tsx         # Profile screen
│   ├── login.tsx               # Login screen with role selection
│   └── _layout.tsx             # Root layout with auth flow
├── api/
│   ├── client.ts               # Axios configuration
│   ├── auth.ts                 # Authentication services
│   ├── students.ts             # Student API services
│   ├── lessons.ts              # Lesson API services
│   └── assignments.ts          # Assignment API services
├── store/
│   └── authStore.ts            # Zustand authentication store
├── components/
│   └── FormField.tsx           # Reusable form field component
├── constants/
│   └── Colors.ts               # Theme colors
├── hooks/
│   └── use-color-scheme.ts     # Dark mode hook
└── package.json
```

## Authentication Flow

1. User opens the app
2. App checks for saved authentication token in AsyncStorage
3. If token exists, user is logged in; otherwise, login screen is shown
4. User selects role (Teacher or Student) and enters credentials
5. Token is saved to AsyncStorage upon successful login
6. User is navigated to appropriate home screen based on role
7. All API requests include the token in the Authorization header

## Troubleshooting

### Connection Issues
- Ensure the backend server is running on `http://localhost:3001`
- Check that your device/emulator can reach the backend (use your machine's IP for physical devices)
- Update `API_BASE_URL` in `api/client.ts` with the correct backend URL

### Authentication Issues
- Clear AsyncStorage: Logout and login again
- Check that demo credentials are correct
- Verify the backend is running and accessible

### Build Issues
- Clear node_modules: `rm -rf node_modules && npm install`
- Clear Expo cache: `expo start -c`
- Clear watchman cache: `watchman watch-del-all` (macOS/Linux)

## Development Notes

- The app uses TypeScript for type safety
- All API calls are made through the centralized Axios client
- State management is handled by Zustand for simplicity
- Navigation is managed by Expo Router
- Styling uses React Native StyleSheet for performance

## Future Enhancements

- Push notifications for assignments and classes
- Offline support with local caching
- File upload for resources
- Real-time updates with WebSockets
- Advanced filtering and search
- Student progress tracking
- Attendance management
- Video lesson support

## License

This project is part of the Arabic Teacher Management System.

## Support

For issues or questions, please refer to the backend documentation or contact the development team.
