# HealthMeet - Complete Technical Documentation

## 🎯 Project Overview
HealthMeet is a comprehensive healthcare appointment booking platform with three distinct interfaces:
- **Patient Portal**: Book appointments, manage profile, make payments
- **Doctor Dashboard**: Manage appointments, view earnings, patient records
- **Admin Panel**: Manage doctors, users, system analytics

## 🏗️ Architecture & System Design

### Frontend Architecture
```
Frontend Apps (React.js + Vite):
├── Patient Portal (Port 5177)
├── Admin Panel (Port 5178)
└── Doctor Dashboard (Integrated in Admin Panel)

Tech Stack:
- React.js 18.3.1 (UI Library)
- Vite (Build Tool & Dev Server)
- Tailwind CSS (Styling Framework)
- React Router DOM 6.24.1 (Client-side Routing)
- Axios 1.7.2 (HTTP Client)
- React Toastify 10.0.5 (Notifications)
```

### Backend Architecture
```
Backend API (Node.js + Express):
├── Port: 4000 (Development) / Dynamic (Production)
├── Database: MongoDB with Mongoose ODM
├── Authentication: JWT (JSON Web Tokens)
├── File Storage: Cloudinary (Cloud-based)
├── Payment Gateways: Stripe + Razorpay

Tech Stack:
- Node.js (Runtime Environment)
- Express.js 4.19.2 (Web Framework)
- MongoDB + Mongoose 8.5.1 (Database & ODM)
- JWT (jsonwebtoken 9.0.2) (Authentication)
- Bcrypt 5.1.1 (Password Hashing)
- Cloudinary 2.3.0 (Image Storage)
- Multer 1.4.5-lts.1 (File Upload Handling)
- Stripe 16.5.0 (International Payments)
- Razorpay 2.9.4 (Indian Payments)
- Validator 13.12.0 (Data Validation)
```

## 📊 Database Schema Design

### User Model (patients)
```javascript
{
  name: String (required),
  email: String (required, unique),
  image: String (default: base64 avatar),
  phone: String (default: '000000000'),
  address: {
    line1: String,
    line2: String
  },
  gender: String (default: 'Not Selected'),
  dob: String (default: 'Not Selected'),
  age: Number (optional),
  password: String (required, hashed)
}
```

### Doctor Model
```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (required, hashed),
  image: String (required, Cloudinary URL),
  speciality: String (required),
  degree: String (required),
  experience: String (required),
  about: String (required),
  available: Boolean (default: true),
  fees: Number (required),
  slots_booked: Object {
    "day_month_year": ["time1", "time2", ...]
  },
  address: {
    line1: String,
    line2: String
  },
  date: Number (timestamp)
}
```

### Appointment Model
```javascript
{
  userId: String (required),
  docId: String (required),
  slotDate: String (required, format: "day_month_year"),
  slotTime: String (required, format: "HH:MM"),
  userData: Object (patient details snapshot),
  docData: Object (doctor details snapshot),
  amount: Number (required, consultation fee),
  date: Number (booking timestamp),
  cancelled: Boolean (default: false),
  payment: Boolean (default: false),
  isCompleted: Boolean (default: false)
}
```

## 🔐 Authentication & Authorization System

### JWT Implementation
```javascript
// Token Generation (Login)
const token = jwt.sign({id: user._id}, process.env.JWT_SECRET)

// Token Verification (Middleware)
const token_decode = jwt.verify(token, process.env.JWT_SECRET)
req.body.userId = token_decode.id  // Inject user ID into request
```

### Role-Based Access Control
```javascript
// Patient Middleware (authUser.js)
- Validates JWT token from headers
- Injects userId into request body
- Protects patient-specific routes

// Doctor Middleware (authDoctor.js)  
- Validates doctor JWT token
- Injects docId into request body
- Protects doctor dashboard routes

// Admin Middleware (authAdmin.js)
- Validates admin credentials against env variables
- Protects administrative functions
- Uses email+password combination as token payload
```

## 💳 Payment System Architecture

### Dual Payment Gateway Implementation
```javascript
// Payment Gateway Initialization
const stripeInstance = new stripe(process.env.STRIPE_SECRET_KEY)
const razorpayInstance = new razorpay({
    key_id: process.env.RAZORPAY_KEY_ID,
    key_secret: process.env.RAZORPAY_KEY_SECRET,
})

// Payment Flow:
1. User selects payment method (Stripe/Razorpay)
2. Backend creates payment order/session
3. Frontend handles payment UI
4. Backend verifies payment completion
5. Appointment status updated to "paid"
```

### Payment Verification Process
```javascript
// Razorpay Verification
- Server creates order with appointmentId as receipt
- Client completes payment
- Server fetches order status from Razorpay API
- If status === 'paid', mark appointment as paid

// Stripe Verification
- Server creates checkout session with success/cancel URLs
- Client redirects to Stripe Checkout
- Stripe redirects back with success parameter
- Server updates appointment based on success status
```

## 🛡️ Error Handling & Data Validation

### Input Validation Strategy
```javascript
// Registration Validation
if (!name || !email || !password) {
    return res.json({ success: false, message: 'Missing Details' })
}
if (!validator.isEmail(email)) {
    return res.json({ success: false, message: 'Enter a valid email' })
}
if (password.length < 8) {
    return res.json({ success: false, message: 'Enter a strong password' })
}

// Database Validation
- Unique email constraints
- Required field validations
- Data type validations (Mongoose schema)
```

### Error Handling Patterns
```javascript
// Try-Catch Pattern (Used throughout)
try {
    // Business logic
    const result = await someOperation()
    res.json({ success: true, result })
} catch (error) {
    console.log(error)  // Server-side logging
    res.json({ success: false, message: error.message })
}

// Frontend Error Display
if (data.success) {
    toast.success(data.message)
} else {
    toast.error(data.message)
}
```

### Common Error Scenarios & Solutions
```javascript
// Double Booking Prevention
if (slots_booked[slotDate]) {
    if (slots_booked[slotDate].includes(slotTime)) {
        return res.json({ success: false, message: 'Slot Not Available' })
    }
}

// Unauthorized Access
if (appointmentData.userId !== userId) {
    return res.json({ success: false, message: 'Unauthorized action' })
}

// Payment Verification
if (!appointmentData || appointmentData.cancelled) {
    return res.json({ success: false, message: 'Appointment Cancelled or not found' })
}

// Database Connection Error
mongoose.connection.on('connected', () => console.log("Database Connected"))
// Note: "Do not use '@' symbol in database password else it will show error"
```

## 🔄 API Endpoints & Routes

### User Routes (/api/user/)
```javascript
POST /register - User registration
POST /login - User authentication  
GET /get-profile - Get user profile (protected)
POST /update-profile - Update user profile (protected, with file upload)
POST /book-appointment - Book appointment (protected)
GET /appointments - Get user appointments (protected)
POST /cancel-appointment - Cancel appointment (protected)
POST /payment-razorpay - Create Razorpay order (protected)
POST /verifyRazorpay - Verify Razorpay payment (protected)
POST /payment-stripe - Create Stripe session (protected)
POST /verifyStripe - Verify Stripe payment (protected)
```

### Doctor Routes (/api/doctor/)
```javascript
POST /login - Doctor authentication
POST /cancel-appointment - Cancel appointment (protected)
GET /appointments - Get doctor appointments (protected)
GET /list - Get all doctors (public)
POST /change-availability - Toggle doctor availability (protected)
POST /complete-appointment - Mark appointment complete (protected)
GET /dashboard - Get doctor dashboard data (protected)
GET /profile - Get doctor profile (protected)
POST /update-profile - Update doctor profile (protected)
```

### Admin Routes (/api/admin/)
```javascript
POST /add-doctor - Add new doctor (protected, with file upload)
POST /login - Admin authentication
GET /appointments - Get all appointments (protected)
GET /appointment-cancel - Cancel any appointment (protected)
GET /doctors - Get all doctors (protected)
GET /dashboard - Get admin dashboard data (protected)
POST /change-availability - Change doctor availability (protected)
```

## 🖼️ File Upload & Image Management

### Cloudinary Integration
```javascript
// Configuration
cloudinary.config({
    cloud_name: process.env.CLOUDINARY_NAME,
    api_key: process.env.CLOUDINARY_API_KEY,
    api_secret: process.env.CLOUDINARY_SECRET_KEY
});

// File Upload Process
const imageUpload = await cloudinary.uploader.upload(imageFile.path, { 
    resource_type: "image" 
})
const imageURL = imageUpload.secure_url

// Multer Configuration
const storage = multer.diskStorage({
    filename: function (req, file, callback) {
        callback(null, file.originalname)
    }
});
```

## 🎯 Real-time Features & State Management

### Appointment Slot Management
```javascript
// Real-time Slot Filtering (Frontend)
const isSlotAvailable = docInfo.slots_booked[slotDate] && 
    docInfo.slots_booked[slotDate].includes(slotTime) ? false : true

if (isSlotAvailable) {
    timeSlots.push({
        datetime: new Date(currentDate),
        time: formattedTime
    })
}

// Slot Release on Cancellation
slots_booked[slotDate] = slots_booked[slotDate].filter(e => e !== slotTime)
await doctorModel.findByIdAndUpdate(docId, { slots_booked })
```

### React Context State Management
```javascript
// App Context (Global State)
const AppContext = createContext()
- token (authentication state)
- userData (current user data)
- doctors (doctors list)
- currency (application currency)

// Admin Context (Admin-specific state)
const AdminContext = createContext()
- aToken (admin authentication)
- appointments (all appointments)
- doctors (doctor management)
- dashData (dashboard statistics)

// Doctor Context (Doctor-specific state)  
const DoctorContext = createContext()
- dToken (doctor authentication)
- appointments (doctor's appointments)
- dashData (doctor dashboard data)
```

## 🚀 Deployment & Environment Configuration

### Environment Variables (.env)
```bash
# Database
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/

# JWT Secret
JWT_SECRET=your_jwt_secret_key_here

# Admin Credentials
ADMIN_EMAIL=admin@prescripto.com
ADMIN_PASSWORD=greatstack123

# Cloudinary Configuration
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET_KEY=your_secret_key

# Payment Gateways
RAZORPAY_KEY_ID=rzp_test_key_id
RAZORPAY_KEY_SECRET=your_key_secret
STRIPE_SECRET_KEY=sk_test_stripe_key

# Application Settings
PORT=4000
CURRENCY=inr
```

### Deployment Configuration
```json
// vercel.json (Backend Deployment)
{
  "version": 2,
  "builds": [{"src": "server.js", "use": "@vercel/node"}],
  "routes": [{"src": "/(.*)", "dest": "/server.js"}]
}

// Frontend Environment Variables
VITE_BACKEND_URL=https://healthmeet-backend-x7sz.onrender.com
VITE_CURRENCY=₹
VITE_RAZORPAY_KEY_ID=rzp_test_key_id
```

## 🔍 Security Measures

### Password Security
```javascript
// Password Hashing (Registration)
const salt = await bcrypt.genSalt(10)
const hashedPassword = await bcrypt.hash(password, salt)

// Password Verification (Login)
const isMatch = await bcrypt.compare(password, user.password)
```

### CORS Configuration
```javascript
app.use(cors())  // Development (open)

// Production (recommended)
app.use(cors({
    origin: ['https://your-frontend-domain.com'],
    credentials: true
}))
```

### Data Sanitization
```javascript
// Remove sensitive data from responses
const docData = await doctorModel.findById(docId).select("-password")
const userData = await userModel.findById(userId).select("-password")
```

## 📱 Responsive Design & User Experience

### Tailwind CSS Implementation
```javascript
// Mobile-first approach
className="w-full grid grid-cols-auto gap-4 pt-5 gap-y-6 px-3 sm:px-0"

// Responsive breakpoints
- Mobile: default (320px+)
- Tablet: sm: (640px+)  
- Desktop: md: (768px+)
- Large: lg: (1024px+)
```

### Toast Notifications System
```javascript
// Success notifications
toast.success('Appointment Booked Successfully!')

// Error notifications  
toast.error('Slot Not Available')

// Warning notifications
toast.warning('Login to book appointment')
```

## 🧪 Testing & Debugging

### Error Logging Strategy
```javascript
// Server-side logging
console.log(error)  // Log full error object
res.json({ success: false, message: error.message })

// Client-side error handling
try {
    const { data } = await axios.post(endpoint, payload)
    if (data.success) {
        // Handle success
    } else {
        toast.error(data.message)
    }
} catch (error) {
    console.log(error)
    toast.error('Something went wrong. Please try again.')
}
```

### Payment Testing
```javascript
// Test Card Details
Stripe: 4242424242424242 (Visa)
Razorpay: 4111111111111111 (Visa)
Expiry: Any future date
CVC: Any 3 digits
```

## 🎯 Performance Optimizations

### Image Optimization
- Cloudinary automatic optimization
- Base64 default avatars to reduce API calls
- Lazy loading for large image lists

### Database Query Optimization
```javascript
// Selective field fetching
.select(['-password', '-email'])  // Exclude sensitive fields
.select("-password")              // Exclude single field

// Efficient appointment queries
const appointments = await appointmentModel.find({ userId })
const appointments = await appointmentModel.find({ docId })
```

### Frontend Performance
- Vite for fast development and optimized builds
- React.memo() for preventing unnecessary re-renders
- Context API for avoiding prop drilling
- Lazy loading of components

This comprehensive documentation covers all technical aspects of the HealthMeet project, including architecture, error handling, security measures, and implementation details. You can use this with ChatGPT to get specific answers about any aspect of the project.