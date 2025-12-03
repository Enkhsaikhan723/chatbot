# Эцэг эхийн чатбот (School Parent Dashboard)

A comprehensive full-stack school parent dashboard system built with Next.js 14, React, TypeScript, PostgreSQL, and Drizzle ORM. Parents can view their children's attendance, homework, exam results, and interact with an AI-powered chatbot.

## 🚀 Features

- **Student Management**: View and select students by grade and group
- **Real-time Chat Interface**: Ask questions about attendance, homework, and exams
- **Comprehensive Statistics**: Track attendance percentage, homework completion, and exam scores
- **Subject-Specific Analytics**: View detailed statistics for each subject
- **Parent Authentication**: Secure login system for parents
- **Responsive Design**: Clean, modern UI built with Tailwind CSS

## 🛠️ Tech Stack

- **Frontend**: Next.js 14 (App Router), React, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM
- **AI Integration**: OpenAI API (placeholder ready)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- Node.js 18.x or higher
- PostgreSQL 14.x or higher
- npm or yarn package manager

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
cd Chatbot
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Set Up PostgreSQL Database

Create a new PostgreSQL database:

```bash
# Login to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE school_dashboard;

# Exit psql
\q
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit `.env` with your database credentials:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/school_dashboard
AUTH_SECRET=your-secret-key-here
OPENAI_API_KEY=sk-your-key-here
```

Replace:
- `username` with your PostgreSQL username
- `password` with your PostgreSQL password
- Update `AUTH_SECRET` with a random secure string
- `OPENAI_API_KEY` is optional for now (placeholder)

### 5. Initialize Database Schema

Run the SQL scripts to create tables:

```bash
# Connect to your database
psql -U username -d school_dashboard

# Run the schema creation script
\i scripts/001-create-tables.sql

# Run the seed data script
\i scripts/002-seed-data.sql

# Exit psql
\q
```

**Alternative: Using psql directly from command line**

```bash
psql -U username -d school_dashboard -f scripts/001-create-tables.sql
psql -U username -d school_dashboard -f scripts/002-seed-data.sql
```

### 6. Generate Drizzle Schema (Optional)

If you want to use Drizzle Kit:

```bash
npm run db:generate
```

### 7. Start the Development Server

```bash
npm run dev
```

The application will be available at: **http://localhost:3000**

## 👤 Test Credentials

Use these credentials to login:

- **Email**: `batmunkh@gmail.com`
- **Password**: Any password (authentication is simplified for demo)

## 📁 Project Structure

```
Chatbot/
├── app/
│   ├── api/                    # API routes
│   │   ├── auth/
│   │   │   └── login/         # Authentication endpoint
│   │   ├── attendance/        # Attendance endpoints
│   │   ├── chat/              # Chat/AI endpoint
│   │   ├── exams/             # Exams endpoint
│   │   ├── homework/          # Homework endpoints
│   │   ├── students/          # Students endpoint
│   │   ├── subjects/          # Subjects endpoint
│   │   └── student/[id]/
│   │       └── summary/       # Student summary endpoint
│   ├── dashboard/             # Main dashboard page
│   ├── login/                 # Login page
│   ├── globals.css            # Global styles
│   ├── layout.tsx             # Root layout
│   └── page.tsx               # Home page (redirects to login)
├── components/
│   ├── ChatInterface.tsx      # Chat component
│   ├── StudentProfile.tsx     # Right sidebar profile
│   └── StudentSelector.tsx    # Left sidebar student selector
├── lib/
│   └── db/
│       ├── index.ts           # Database connection
│       └── schema.ts          # Drizzle schema definitions
├── scripts/
│   ├── 001-create-tables.sql  # Database schema
│   └── 002-seed-data.sql      # Sample data with Mongolian names
├── drizzle.config.ts          # Drizzle configuration
├── next.config.js             # Next.js configuration
├── tailwind.config.ts         # Tailwind CSS configuration
├── tsconfig.json              # TypeScript configuration
├── package.json               # Dependencies
└── README.md                  # This file
```

## 🗄️ Database Schema

The system uses 9 main tables:

1. **students** - Student information
2. **parents** - Parent accounts
3. **parent_student** - Parent-student relationships
4. **subjects** - School subjects
5. **daily_attendance** - Daily attendance records
6. **homeworks** - Homework assignments
7. **homework_status** - Student homework completion status
8. **exams** - Exam information
9. **exam_results** - Student exam scores

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/login` - Parent login

### Students
- `GET /api/students` - Get all students (with optional filters)
- `GET /api/student/[id]/summary` - Get student summary with stats

### Attendance
- `GET /api/attendance/day?student_id=X&date=Y` - Get daily attendance
- `GET /api/attendance/subject?student_id=X&subject_id=Y` - Get subject attendance

### Homework
- `GET /api/homework/day?student_id=X&date=Y` - Get homework by date
- `GET /api/homework/subject?student_id=X&subject_id=Y` - Get homework by subject

### Exams
- `GET /api/exams?student_id=X` - Get student exam results

### Subjects
- `GET /api/subjects` - Get all subjects

### Chat
- `POST /api/chat` - Process chat question with intent parsing

Request body:
```json
{
  "student_id": 1,
  "question": "Ирц хэрхэн байна?"
}
```

Response:
```json
{
  "intent": "attendance",
  "data": {...},
  "response_template": "...",
  "student": {...},
  "ai_ready": true
}
```

## 🤖 Chatbot Features

The chatbot uses keyword-based intent parsing to understand questions about:

- **Attendance** (ирц) - Shows attendance percentage and recent records
- **Homework** (даалгавар) - Shows homework completion status
- **Exams** (шалгалт, оноо) - Shows exam results and averages

### Example Questions:

- "Сүүлийн үеийн ирц хэрхэн байна?" (How is recent attendance?)
- "Гэрийн даалгавраа хэрхэн хийж байна?" (How is homework completion?)
- "Сүүлийн шалгалтын үр дүн?" (What are the latest exam results?)

## 🎨 UI Features

### Left Sidebar - Student Selector
- Search students by name
- Filter by grade (1-12)
- Filter by group (а-е)
- Displays all accessible students

### Center Panel - Chat Interface
- Quick action buttons for common queries
- Real-time chat with bot responses
- Message history per student
- Loading indicators

### Right Sidebar - Student Profile
- Student avatar and info
- Overall statistics (attendance, homework, last exam)
- Subject selector dropdown
- Subject-specific analytics
- Recent homework list with status

## 🔒 Authentication

The current implementation uses a simplified authentication system:

- Parents login with email (any password accepted for demo)
- Token stored in localStorage
- Dashboard protected route (redirects to login if not authenticated)

**For production**, implement:
- JWT tokens with proper expiration
- Password hashing with bcrypt (structure already in place)
- Refresh token mechanism
- Session management

## 🚧 Future Enhancements

1. **OpenAI Integration**
   - Replace intent parser with GPT-4 for natural language understanding
   - Generate contextual responses based on student data

2. **Real-time Notifications**
   - WebSocket integration for real-time updates
   - Push notifications for important events

3. **Advanced Analytics**
   - Trend charts for attendance and grades
   - Comparative analysis across subjects
   - Predictive insights

4. **Teacher Communication**
   - Direct messaging with teachers
   - Schedule parent-teacher meetings
   - View teacher feedback

5. **Mobile App**
   - React Native mobile version
   - Responsive design improvements

## 🐛 Troubleshooting

### Database Connection Issues

If you get a connection error:

1. Verify PostgreSQL is running:
```bash
# Windows
pg_ctl status

# Mac/Linux
sudo systemctl status postgresql
```

2. Check your `.env` file has correct credentials
3. Ensure the database exists:
```bash
psql -U postgres -c "\l" | grep school_dashboard
```

### Port Already in Use

If port 3000 is already in use:

```bash
# Find and kill the process (Windows)
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:3000 | xargs kill -9
```

Or run on a different port:

```bash
npm run dev -- -p 3001
```

### Module Not Found Errors

Clear node_modules and reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
```

## 📝 Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run db:generate  # Generate Drizzle migrations
npm run db:push      # Push schema to database
npm run db:studio    # Open Drizzle Studio
```

## 📄 License

This project is created for educational and demonstration purposes.

## 👨‍💻 Developer

Built with ❤️ using Next.js 14, React, TypeScript, and Tailwind CSS.

---

**Note**: This is a demonstration project. For production use, implement proper security measures, error handling, and testing.

