# 🎨 Modern Component Examples - Copy & Paste Ready

## Quick Reference for Building New Pages

---

## 📄 Page Template

```jsx
import DashboardLayout from '../components/ui/DashboardLayout';
import Card, { CardBody, CardHeader } from '../components/ui/Card';
import Button from '../components/ui/Button';
import { YourIcon } from 'lucide-react';
import { motion } from 'framer-motion';

const YourPage = () => {
  return (
    <DashboardLayout>
      <div className="space-y-6">
        {/* Page Header */}
        <div className="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <h1 className="text-3xl font-bold text-gray-900">Page Title</h1>
            <p className="text-gray-600 mt-1">Page description</p>
          </div>
          <Button variant="primary" icon={YourIcon}>
            Primary Action
          </Button>
        </div>

        {/* Your Content Here */}
      </div>
    </DashboardLayout>
  );
};

export default YourPage;
```

---

## 🎴 Card Layouts

### Basic Card
```jsx
<Card glass hover>
  <CardHeader>
    <h2 className="text-xl font-bold text-gray-900">Card Title</h2>
    <p className="text-sm text-gray-500 mt-1">Subtitle</p>
  </CardHeader>
  <CardBody>
    <p className="text-gray-700">Your content here</p>
  </CardBody>
</Card>
```

### Stat Card with Icon
```jsx
<Card glass hover>
  <CardBody className="relative overflow-hidden">
    {/* Background Gradient */}
    <div className="absolute top-0 right-0 w-24 h-24 bg-gradient-to-br from-blue-500 to-blue-600 opacity-10 rounded-full -mr-8 -mt-8"></div>
    
    <div className="flex items-start justify-between mb-4">
      <div className="bg-blue-50 p-3 rounded-xl">
        <Calendar className="w-6 h-6 text-blue-600" />
      </div>
    </div>
    
    <h3 className="text-sm font-medium text-gray-600 mb-1">Metric Name</h3>
    <p className="text-3xl font-bold text-gray-900 mb-2">42</p>
    <p className="text-xs text-gray-500 flex items-center">
      <TrendingUp className="w-3 h-3 mr-1" />
      +12% from last month
    </p>
  </CardBody>
</Card>
```

### Grid of Cards
```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {items.map((item, index) => (
    <motion.div
      key={item.id}
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ delay: index * 0.1 }}
    >
      <Card hover glass>
        <CardBody>
          {/* Card content */}
        </CardBody>
      </Card>
    </motion.div>
  ))}
</div>
```

---

## 🔘 Button Variants

### Primary Button
```jsx
<Button variant="primary" size="md">
  Click Me
</Button>
```

### Button with Icon
```jsx
import { Calendar } from 'lucide-react';

<Button variant="primary" icon={Calendar} iconPosition="left">
  Book Appointment
</Button>
```

### Button Group
```jsx
<div className="flex gap-3">
  <Button variant="primary">
    Save Changes
  </Button>
  <Button variant="outline">
    Cancel
  </Button>
</div>
```

### Loading Button
```jsx
<Button variant="primary" loading={isLoading} disabled={isLoading}>
  {isLoading ? 'Processing...' : 'Submit'}
</Button>
```

### All Variants
```jsx
<div className="space-y-3">
  <Button variant="primary">Primary</Button>
  <Button variant="secondary">Secondary</Button>
  <Button variant="outline">Outline</Button>
  <Button variant="ghost">Ghost</Button>
  <Button variant="danger">Danger</Button>
</div>
```

---

## 🏷️ Status Badges

```jsx
{/* Success Badge */}
<span className="inline-flex items-center px-3 py-1 rounded-full bg-green-100 text-green-700 text-xs font-semibold border border-green-200">
  <CheckCircle className="w-3 h-3 mr-1" />
  Active
</span>

{/* Warning Badge */}
<span className="inline-flex items-center px-3 py-1 rounded-full bg-yellow-100 text-yellow-700 text-xs font-semibold border border-yellow-200">
  <AlertCircle className="w-3 h-3 mr-1" />
  Pending
</span>

{/* Error Badge */}
<span className="inline-flex items-center px-3 py-1 rounded-full bg-red-100 text-red-700 text-xs font-semibold border border-red-200">
  <X className="w-3 h-3 mr-1" />
  Cancelled
</span>

{/* Info Badge */}
<span className="inline-flex items-center px-3 py-1 rounded-full bg-blue-100 text-blue-700 text-xs font-semibold border border-blue-200">
  <Info className="w-3 h-3 mr-1" />
  Info
</span>
```

---

## 📝 Form Elements

### Input Field
```jsx
<div>
  <label className="block text-sm font-medium text-gray-700 mb-2">
    Email Address
  </label>
  <input
    type="email"
    placeholder="you@example.com"
    className="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-all"
  />
</div>
```

### Search Bar
```jsx
<div className="relative">
  <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-5 h-5 text-gray-400" />
  <input
    type="text"
    placeholder="Search..."
    className="w-full pl-10 pr-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-all"
  />
</div>
```

### Select Dropdown
```jsx
<select className="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary">
  <option>Select an option</option>
  <option>Option 1</option>
  <option>Option 2</option>
</select>
```

### Textarea
```jsx
<textarea
  rows="4"
  placeholder="Enter your message..."
  className="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-all resize-none"
/>
```

---

## 🎭 Modals

### Basic Modal
```jsx
import { AnimatePresence } from 'framer-motion';

const [isOpen, setIsOpen] = useState(false);

<AnimatePresence>
  {isOpen && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      className="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center p-4"
      onClick={() => setIsOpen(false)}
    >
      <motion.div
        initial={{ scale: 0.9, opacity: 0 }}
        animate={{ scale: 1, opacity: 1 }}
        exit={{ scale: 0.9, opacity: 0 }}
        onClick={(e) => e.stopPropagation()}
        className="bg-white rounded-2xl shadow-2xl max-w-md w-full"
      >
        {/* Header */}
        <div className="p-6 border-b border-gray-100 flex items-center justify-between">
          <h2 className="text-2xl font-bold text-gray-900">Modal Title</h2>
          <button
            onClick={() => setIsOpen(false)}
            className="p-2 rounded-lg hover:bg-gray-100 transition-colors"
          >
            <X className="w-6 h-6 text-gray-600" />
          </button>
        </div>

        {/* Body */}
        <div className="p-6">
          <p className="text-gray-700">Modal content goes here</p>
        </div>

        {/* Footer */}
        <div className="p-6 border-t border-gray-100 flex gap-3">
          <Button variant="primary" className="flex-1">
            Confirm
          </Button>
          <Button variant="ghost" onClick={() => setIsOpen(false)}>
            Cancel
          </Button>
        </div>
      </motion.div>
    </motion.div>
  )}
</AnimatePresence>
```

---

## 📊 Empty States

```jsx
<Card glass>
  <CardBody className="py-16">
    <div className="text-center">
      <FileText className="w-16 h-16 text-gray-300 mx-auto mb-4" />
      <h3 className="text-lg font-semibold text-gray-900 mb-2">
        No data found
      </h3>
      <p className="text-gray-600 mb-6">
        Get started by adding your first item
      </p>
      <Button variant="primary" icon={Plus}>
        Add New
      </Button>
    </div>
  </CardBody>
</Card>
```

---

## 🎬 Animations

### Fade In
```jsx
<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

### Slide Up
```jsx
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4 }}
>
  Content
</motion.div>
```

### Stagger Children
```jsx
<motion.div
  initial="hidden"
  animate="visible"
  variants={{
    hidden: { opacity: 0 },
    visible: {
      opacity: 1,
      transition: {
        staggerChildren: 0.1
      }
    }
  }}
>
  {items.map(item => (
    <motion.div
      key={item.id}
      variants={{
        hidden: { opacity: 0, y: 20 },
        visible: { opacity: 1, y: 0 }
      }}
    >
      {item.content}
    </motion.div>
  ))}
</motion.div>
```

### Hover Scale
```jsx
<motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  className="px-6 py-3 bg-primary text-white rounded-xl"
>
  Hover Me
</motion.button>
```

---

## 📋 Lists & Tables

### List with Icons
```jsx
<div className="space-y-3">
  {items.map((item) => (
    <div key={item.id} className="flex items-center gap-3 p-4 rounded-xl bg-gray-50 hover:bg-gray-100 transition-colors">
      <div className="bg-primary/10 p-2 rounded-lg">
        <item.icon className="w-5 h-5 text-primary" />
      </div>
      <div className="flex-1">
        <h4 className="font-semibold text-gray-900">{item.title}</h4>
        <p className="text-sm text-gray-500">{item.description}</p>
      </div>
      <ChevronRight className="w-5 h-5 text-gray-400" />
    </div>
  ))}
</div>
```

### Timeline
```jsx
<div className="space-y-6">
  {events.map((event, index) => (
    <div key={event.id} className="flex gap-4">
      <div className="flex flex-col items-center">
        <div className="w-10 h-10 rounded-full bg-primary flex items-center justify-center">
          <event.icon className="w-5 h-5 text-white" />
        </div>
        {index < events.length - 1 && (
          <div className="w-0.5 h-full bg-gray-200 mt-2"></div>
        )}
      </div>
      <div className="flex-1 pb-8">
        <h4 className="font-semibold text-gray-900">{event.title}</h4>
        <p className="text-sm text-gray-600 mt-1">{event.description}</p>
        <p className="text-xs text-gray-400 mt-2">{event.time}</p>
      </div>
    </div>
  ))}
</div>
```

---

## 🎨 Gradient Backgrounds

### Card with Gradient
```jsx
<div className="p-8 rounded-2xl bg-gradient-to-br from-primary via-purple-500 to-secondary text-white">
  <h2 className="text-2xl font-bold mb-2">Gradient Card</h2>
  <p className="text-white/90">Beautiful gradient background</p>
</div>
```

### Gradient Border
```jsx
<div className="p-0.5 rounded-2xl bg-gradient-to-r from-primary to-secondary">
  <div className="p-6 rounded-2xl bg-white">
    <p>Content with gradient border</p>
  </div>
</div>
```

### Gradient Text
```jsx
<h1 className="text-4xl font-bold bg-gradient-to-r from-primary via-purple-500 to-secondary bg-clip-text text-transparent">
  Gradient Text
</h1>
```

---

## 🔔 Notifications & Toasts

### Using React Toastify (Already Installed)
```jsx
import { toast } from 'react-toastify';

// Success
toast.success('Operation completed successfully!');

// Error
toast.error('Something went wrong!');

// Info
toast.info('New update available');

// Warning
toast.warning('Please review your information');

// Custom with options
toast.success('Saved!', {
  position: 'top-right',
  autoClose: 3000,
  hideProgressBar: false,
  closeOnClick: true,
  pauseOnHover: true,
  draggable: true,
});
```

---

## 📱 Responsive Grid Examples

### 1-2-3 Column Grid
```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {items.map(item => (
    <Card key={item.id}>{/* Content */}</Card>
  ))}
</div>
```

### 1-2-4 Column Grid
```jsx
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
  {items.map(item => (
    <Card key={item.id}>{/* Content */}</Card>
  ))}
</div>
```

### Responsive Flex
```jsx
<div className="flex flex-col md:flex-row gap-6">
  <div className="flex-1">{/* Column 1 */}</div>
  <div className="flex-1">{/* Column 2 */}</div>
</div>
```

---

## 🎯 Common Icon Patterns

```jsx
import {
  Calendar,      // Appointments, dates
  User,          // Profile, patients
  Stethoscope,   // Doctors, medical
  FileText,      // Documents, records
  Pill,          // Prescriptions, medications
  Activity,      // Health metrics, vitals
  Heart,         // Favorites, wellness
  Clock,         // Time, schedules
  MapPin,        // Location
  Phone,         // Contact
  Mail,          // Email
  CheckCircle,   // Success, completed
  AlertCircle,   // Warning, pending
  X,             // Error, close
  Search,        // Search functionality
  Filter,        // Filtering
  Download,      // Downloads
  Upload,        // Uploads
  Eye,           // View, preview
  Edit,          // Edit actions
  Trash,         // Delete
  Plus,          // Add new
  ChevronRight,  // Navigation, next
  Menu,          // Mobile menu
  Bell,          // Notifications
  Settings,      // Settings
  LogOut,        // Logout
} from 'lucide-react';
```

---

## 💡 Pro Tips

### Hover Cards
```jsx
<div className="group p-6 rounded-2xl bg-white border border-gray-100 hover:shadow-xl hover:-translate-y-2 transition-all duration-300 cursor-pointer">
  <div className="mb-4 opacity-0 group-hover:opacity-100 transition-opacity">
    <Button variant="primary" size="sm">Action</Button>
  </div>
  <h3 className="font-semibold text-gray-900">Hover to reveal button</h3>
</div>
```

### Loading Skeleton
```jsx
<div className="animate-pulse space-y-4">
  <div className="h-4 bg-gray-200 rounded w-3/4"></div>
  <div className="h-4 bg-gray-200 rounded w-1/2"></div>
  <div className="h-32 bg-gray-200 rounded"></div>
</div>
```

### Glassmorphism Effect
```jsx
<div className="bg-white/70 backdrop-blur-xl border border-white/20 shadow-xl rounded-2xl p-6">
  Frosted glass effect
</div>
```

---

## 🎨 Color Usage Guide

```jsx
// Primary Actions
className="bg-primary text-white"

// Secondary Actions  
className="bg-secondary text-white"

// Accent Highlights
className="bg-accent text-white"

// Success States
className="bg-green-100 text-green-700"

// Warning States
className="bg-yellow-100 text-yellow-700"

// Error States
className="bg-red-100 text-red-700"

// Info States
className="bg-blue-100 text-blue-700"

// Neutral Backgrounds
className="bg-gray-50"
```

---

**🎉 These are production-ready, copy-paste components! Mix and match to build your pages quickly.**

**Need more examples? Check the source code in:**
- `Dashboard.jsx` - Full dashboard implementation
- `HealthRecords.jsx` - Advanced filtering and modals
- `DashboardLayout.jsx` - Sidebar and header patterns
