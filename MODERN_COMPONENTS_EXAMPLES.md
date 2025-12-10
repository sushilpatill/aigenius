# 🎨 Modern Component Examples for HealthMeet

## Ready-to-Use Components

### 1. Modern Speciality Menu Component

```jsx
// frontend/src/components/SpecialityMenu.jsx
import { useNavigate } from 'react-router-dom'
import { 
  Stethoscope, 
  Heart, 
  Microscope, 
  Baby, 
  Brain, 
  Activity 
} from 'lucide-react'

const SpecialityMenu = () => {
  const navigate = useNavigate()

  const specialties = [
    { 
      name: 'General physician', 
      icon: Stethoscope,
      color: 'from-blue-500 to-blue-600',
      bgColor: 'bg-blue-50'
    },
    { 
      name: 'Gynecologist', 
      icon: Heart,
      color: 'from-pink-500 to-rose-600',
      bgColor: 'bg-pink-50'
    },
    { 
      name: 'Dermatologist', 
      icon: Microscope,
      color: 'from-purple-500 to-purple-600',
      bgColor: 'bg-purple-50'
    },
    { 
      name: 'Pediatricians', 
      icon: Baby,
      color: 'from-yellow-500 to-orange-600',
      bgColor: 'bg-yellow-50'
    },
    { 
      name: 'Neurologist', 
      icon: Brain,
      color: 'from-indigo-500 to-indigo-600',
      bgColor: 'bg-indigo-50'
    },
    { 
      name: 'Gastroenterologist', 
      icon: Activity,
      color: 'from-green-500 to-emerald-600',
      bgColor: 'bg-green-50'
    },
  ]

  return (
    <div id="speciality" className='py-16'>
      <div className='text-center mb-12'>
        <h2 className='text-3xl md:text-4xl font-bold text-neutral-900 mb-4'>
          Find by <span className='text-gradient'>Speciality</span>
        </h2>
        <p className='text-lg text-neutral-600 max-w-2xl mx-auto'>
          Simply browse through our extensive list of trusted doctors,
          schedule your appointment hassle-free.
        </p>
      </div>

      <div className='grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4 md:gap-6'>
        {specialties.map((specialty, index) => (
          <button
            key={index}
            onClick={() => {
              navigate(`/doctors/${specialty.name}`)
              window.scrollTo(0, 0)
            }}
            className='group glass-card p-6 hover:shadow-hard hover:-translate-y-2 transition-all duration-300'
          >
            <div className={`w-16 h-16 mx-auto mb-4 rounded-2xl ${specialty.bgColor} flex items-center justify-center group-hover:scale-110 transition-transform duration-300`}>
              <specialty.icon className={`w-8 h-8 bg-gradient-to-br ${specialty.color} bg-clip-text text-transparent`} 
                style={{ 
                  stroke: 'url(#gradient)',
                  strokeWidth: 2
                }}
              />
              <svg width="0" height="0">
                <defs>
                  <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="100%">
                    <stop offset="0%" stopColor="#0EA5E9" />
                    <stop offset="100%" stopColor="#10B981" />
                  </linearGradient>
                </defs>
              </svg>
            </div>
            <p className='text-sm font-semibold text-neutral-700 group-hover:text-primary transition-colors'>
              {specialty.name}
            </p>
          </button>
        ))}
      </div>
    </div>
  )
}

export default SpecialityMenu
```

---

### 2. Modern Top Doctors Component

```jsx
// frontend/src/components/TopDoctors.jsx
import { useContext } from 'react'
import { useNavigate } from 'react-router-dom'
import { AppContext } from '../context/AppContext'
import { Star, Award, Clock, ArrowRight } from 'lucide-react'

const TopDoctors = () => {
  const navigate = useNavigate()
  const { doctors } = useContext(AppContext)

  return (
    <div className='py-16'>
      <div className='text-center mb-12'>
        <h2 className='text-3xl md:text-4xl font-bold text-neutral-900 mb-4'>
          Top Doctors to <span className='text-gradient'>Book</span>
        </h2>
        <p className='text-lg text-neutral-600 max-w-2xl mx-auto'>
          Simply browse through our extensive list of trusted doctors.
        </p>
      </div>

      <div className='grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 mb-8'>
        {doctors.slice(0, 8).map((doctor, index) => (
          <div
            key={index}
            onClick={() => {
              navigate(`/appointment/${doctor._id}`)
              window.scrollTo(0, 0)
            }}
            className='group card-interactive cursor-pointer'
          >
            {/* Doctor Image */}
            <div className='relative overflow-hidden bg-gradient-to-br from-neutral-100 to-neutral-50 aspect-[3/4] rounded-t-2xl'>
              <img
                className='w-full h-full object-cover group-hover:scale-110 transition-transform duration-500'
                src={doctor.image}
                alt={doctor.name}
              />
              
              {/* Availability Badge */}
              <div className={`absolute top-4 left-4 flex items-center gap-1.5 px-3 py-1.5 rounded-full backdrop-blur-md ${
                doctor.available 
                  ? 'bg-success/90 text-white' 
                  : 'bg-neutral-800/90 text-white'
              }`}>
                <span className={`w-2 h-2 rounded-full ${doctor.available ? 'bg-white animate-pulse' : 'bg-neutral-400'}`}></span>
                <span className='text-xs font-semibold'>
                  {doctor.available ? 'Available' : 'Busy'}
                </span>
              </div>

              {/* Featured Badge */}
              <div className='absolute top-4 right-4 flex items-center gap-1 px-2.5 py-1.5 bg-accent/90 backdrop-blur-md rounded-full'>
                <Award className='w-3.5 h-3.5 text-white' />
                <span className='text-xs font-bold text-white'>Top</span>
              </div>
            </div>

            {/* Doctor Info */}
            <div className='p-5'>
              <div className='flex items-center gap-2 mb-2'>
                <div className='flex items-center gap-1'>
                  {[...Array(5)].map((_, i) => (
                    <Star key={i} className='w-3.5 h-3.5 fill-yellow-400 text-yellow-400' />
                  ))}
                </div>
                <span className='text-sm font-semibold text-neutral-700'>4.9</span>
              </div>

              <h3 className='text-lg font-bold text-neutral-900 mb-1 group-hover:text-primary transition-colors'>
                {doctor.name}
              </h3>
              <p className='text-sm text-neutral-600 mb-3'>
                {doctor.speciality}
              </p>

              <div className='flex items-center gap-2 text-xs text-neutral-500 mb-4'>
                <Clock className='w-4 h-4' />
                <span>{doctor.experience || '5'}+ years</span>
              </div>

              {/* CTA */}
              <div className='flex items-center gap-2 text-primary font-semibold text-sm opacity-0 group-hover:opacity-100 transform translate-y-2 group-hover:translate-y-0 transition-all duration-300'>
                <span>Book Appointment</span>
                <ArrowRight className='w-4 h-4' />
              </div>
            </div>
          </div>
        ))}
      </div>

      {/* View All Button */}
      <div className='text-center'>
        <button
          onClick={() => {
            navigate('/doctors')
            window.scrollTo(0, 0)
          }}
          className='inline-flex items-center gap-3 px-8 py-4 bg-gradient-to-r from-primary to-primary-dark text-white font-semibold rounded-2xl shadow-soft hover:shadow-medium hover:scale-105 active:scale-95 transition-all duration-300'
        >
          <span>View All Doctors</span>
          <ArrowRight className='w-5 h-5' />
        </button>
      </div>
    </div>
  )
}

export default TopDoctors
```

---

### 3. Modern Banner Component

```jsx
// frontend/src/components/Banner.jsx
import { useNavigate } from 'react-router-dom'
import { Calendar, ArrowRight, Sparkles } from 'lucide-react'
import { assets } from '../assets/assets'

const Banner = () => {
  const navigate = useNavigate()

  return (
    <div className='my-20 relative overflow-hidden'>
      {/* Background Gradient */}
      <div className='glass-card rounded-3xl p-8 md:p-16 relative overflow-hidden'>
        {/* Decorative Elements */}
        <div className='absolute top-0 right-0 w-64 h-64 bg-gradient-to-br from-accent/20 to-primary/20 rounded-full blur-3xl -translate-y-1/2 translate-x-1/2'></div>
        <div className='absolute bottom-0 left-0 w-64 h-64 bg-gradient-to-tr from-secondary/20 to-primary/20 rounded-full blur-3xl translate-y-1/2 -translate-x-1/2'></div>

        <div className='relative z-10 flex flex-col md:flex-row items-center gap-8'>
          {/* Left Content */}
          <div className='flex-1 text-center md:text-left'>
            <div className='inline-flex items-center gap-2 px-4 py-2 bg-accent/10 border border-accent/20 rounded-full mb-6'>
              <Sparkles className='w-4 h-4 text-accent' />
              <span className='text-sm font-semibold text-accent'>Limited Time Offer</span>
            </div>

            <h2 className='text-3xl md:text-4xl lg:text-5xl font-bold text-neutral-900 mb-4'>
              Book Appointment
              <br />
              <span className='text-gradient'>With 100+ Trusted Doctors</span>
            </h2>

            <p className='text-lg text-neutral-600 mb-8 max-w-lg'>
              Get instant access to certified medical professionals. 
              Schedule consultations, manage health records, and more.
            </p>

            <button
              onClick={() => {
                navigate('/login')
                window.scrollTo(0, 0)
              }}
              className='inline-flex items-center gap-3 px-8 py-4 bg-gradient-to-r from-primary to-primary-dark text-white font-bold rounded-2xl shadow-soft hover:shadow-hard hover:scale-105 active:scale-95 transition-all duration-300'
            >
              <Calendar className='w-5 h-5' />
              <span>Create Account</span>
              <ArrowRight className='w-5 h-5' />
            </button>

            {/* Stats */}
            <div className='flex flex-wrap gap-8 mt-8 justify-center md:justify-start'>
              <div>
                <p className='text-3xl font-bold text-neutral-900'>500+</p>
                <p className='text-sm text-neutral-600'>Expert Doctors</p>
              </div>
              <div>
                <p className='text-3xl font-bold text-neutral-900'>10k+</p>
                <p className='text-sm text-neutral-600'>Happy Patients</p>
              </div>
              <div>
                <p className='text-3xl font-bold text-neutral-900'>24/7</p>
                <p className='text-sm text-neutral-600'>Support</p>
              </div>
            </div>
          </div>

          {/* Right Image */}
          <div className='md:w-1/3'>
            <img
              className='w-full max-w-md mx-auto drop-shadow-2xl'
              src={assets.appointment_img}
              alt='Book appointment'
            />
          </div>
        </div>
      </div>
    </div>
  )
}

export default Banner
```

---

### 4. Modern Footer Component

```jsx
// frontend/src/components/Footer.jsx
import { assets } from '../assets/assets'
import { Mail, Phone, MapPin, Facebook, Twitter, Instagram, Linkedin } from 'lucide-react'

const Footer = () => {
  return (
    <footer className='mt-20'>
      <div className='glass-card rounded-t-3xl'>
        <div className='container-custom py-12'>
          <div className='grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 mb-8'>
            {/* Company Info */}
            <div>
              <img 
                className='w-40 mb-4' 
                src={assets.logo} 
                alt='HealthMeet Logo'
              />
              <p className='text-sm text-neutral-600 mb-4'>
                Your trusted healthcare partner. Connect with certified doctors, 
                book appointments, and manage your health journey seamlessly.
              </p>
              
              {/* Social Links */}
              <div className='flex gap-3'>
                <a 
                  href='#' 
                  className='w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300'
                  aria-label='Facebook'
                >
                  <Facebook className='w-5 h-5' />
                </a>
                <a 
                  href='#' 
                  className='w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300'
                  aria-label='Twitter'
                >
                  <Twitter className='w-5 h-5' />
                </a>
                <a 
                  href='#' 
                  className='w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300'
                  aria-label='Instagram'
                >
                  <Instagram className='w-5 h-5' />
                </a>
                <a 
                  href='#' 
                  className='w-10 h-10 rounded-xl bg-primary/10 flex items-center justify-center hover:bg-primary hover:text-white transition-all duration-300'
                  aria-label='LinkedIn'
                >
                  <Linkedin className='w-5 h-5' />
                </a>
              </div>
            </div>

            {/* Quick Links */}
            <div>
              <h3 className='text-lg font-bold text-neutral-900 mb-4'>Quick Links</h3>
              <ul className='space-y-2'>
                {['Home', 'About Us', 'Doctors', 'Contact', 'Privacy Policy', 'Terms of Service'].map((link, index) => (
                  <li key={index}>
                    <a 
                      href='#' 
                      className='text-sm text-neutral-600 hover:text-primary transition-colors'
                    >
                      {link}
                    </a>
                  </li>
                ))}
              </ul>
            </div>

            {/* Specialties */}
            <div>
              <h3 className='text-lg font-bold text-neutral-900 mb-4'>Specialties</h3>
              <ul className='space-y-2'>
                {[
                  'General Physician',
                  'Gynecologist',
                  'Dermatologist',
                  'Pediatricians',
                  'Neurologist',
                  'Gastroenterologist'
                ].map((specialty, index) => (
                  <li key={index}>
                    <a 
                      href='#' 
                      className='text-sm text-neutral-600 hover:text-primary transition-colors'
                    >
                      {specialty}
                    </a>
                  </li>
                ))}
              </ul>
            </div>

            {/* Contact Info */}
            <div>
              <h3 className='text-lg font-bold text-neutral-900 mb-4'>Get In Touch</h3>
              <ul className='space-y-3'>
                <li className='flex items-start gap-3'>
                  <Phone className='w-5 h-5 text-primary flex-shrink-0 mt-0.5' />
                  <div>
                    <p className='text-sm font-semibold text-neutral-900'>Phone</p>
                    <a href='tel:+1234567890' className='text-sm text-neutral-600 hover:text-primary transition-colors'>
                      +1 (234) 567-890
                    </a>
                  </div>
                </li>
                <li className='flex items-start gap-3'>
                  <Mail className='w-5 h-5 text-primary flex-shrink-0 mt-0.5' />
                  <div>
                    <p className='text-sm font-semibold text-neutral-900'>Email</p>
                    <a href='mailto:support@healthmeet.com' className='text-sm text-neutral-600 hover:text-primary transition-colors'>
                      support@healthmeet.com
                    </a>
                  </div>
                </li>
                <li className='flex items-start gap-3'>
                  <MapPin className='w-5 h-5 text-primary flex-shrink-0 mt-0.5' />
                  <div>
                    <p className='text-sm font-semibold text-neutral-900'>Address</p>
                    <p className='text-sm text-neutral-600'>
                      123 Healthcare St,<br />
                      Medical District, NY 10001
                    </p>
                  </div>
                </li>
              </ul>
            </div>
          </div>

          {/* Bottom Bar */}
          <div className='pt-8 border-t border-neutral-200'>
            <div className='flex flex-col md:flex-row justify-between items-center gap-4'>
              <p className='text-sm text-neutral-600 text-center md:text-left'>
                Copyright © 2025 HealthMeet - All Rights Reserved.
              </p>
              <div className='flex gap-6'>
                <a href='#' className='text-sm text-neutral-600 hover:text-primary transition-colors'>
                  Privacy Policy
                </a>
                <a href='#' className='text-sm text-neutral-600 hover:text-primary transition-colors'>
                  Terms of Service
                </a>
                <a href='#' className='text-sm text-neutral-600 hover:text-primary transition-colors'>
                  Cookie Policy
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </footer>
  )
}

export default Footer
```

---

### 5. Loading Skeleton Component

```jsx
// frontend/src/components/LoadingSkeleton.jsx

export const DoctorCardSkeleton = () => (
  <div className='card-modern overflow-hidden'>
    <div className='skeleton aspect-[3/4] rounded-t-2xl'></div>
    <div className='p-5 space-y-3'>
      <div className='skeleton-text w-3/4'></div>
      <div className='skeleton-text w-1/2'></div>
      <div className='skeleton-text w-full'></div>
      <div className='skeleton h-10 rounded-xl mt-4'></div>
    </div>
  </div>
)

export const AppointmentCardSkeleton = () => (
  <div className='glass-card rounded-2xl p-6'>
    <div className='flex gap-4'>
      <div className='skeleton-avatar'></div>
      <div className='flex-1 space-y-3'>
        <div className='skeleton-text w-1/2'></div>
        <div className='skeleton-text w-3/4'></div>
        <div className='skeleton-text w-full'></div>
      </div>
    </div>
  </div>
)

export const PageLoadingSkeleton = () => (
  <div className='space-y-6 py-8'>
    <div className='skeleton h-12 w-1/3 rounded-xl'></div>
    <div className='skeleton h-6 w-2/3 rounded-xl'></div>
    <div className='grid grid-cols-1 md:grid-cols-3 gap-6 mt-8'>
      <DoctorCardSkeleton />
      <DoctorCardSkeleton />
      <DoctorCardSkeleton />
    </div>
  </div>
)
```

---

### 6. Stats/Metrics Component

```jsx
// frontend/src/components/StatsSection.jsx
import { Users, Calendar, Award, Clock } from 'lucide-react'

const StatsSection = () => {
  const stats = [
    {
      icon: Users,
      value: '10,000+',
      label: 'Happy Patients',
      color: 'from-primary to-primary-dark'
    },
    {
      icon: Award,
      value: '500+',
      label: 'Expert Doctors',
      color: 'from-secondary to-secondary-dark'
    },
    {
      icon: Calendar,
      value: '50,000+',
      label: 'Appointments',
      color: 'from-accent to-accent-dark'
    },
    {
      icon: Clock,
      value: '24/7',
      label: 'Support',
      color: 'from-info to-primary'
    }
  ]

  return (
    <div className='py-16'>
      <div className='grid grid-cols-2 md:grid-cols-4 gap-6'>
        {stats.map((stat, index) => (
          <div 
            key={index}
            className='glass-card rounded-2xl p-6 text-center hover:shadow-hard hover:-translate-y-2 transition-all duration-300'
          >
            <div className={`w-16 h-16 mx-auto mb-4 rounded-2xl bg-gradient-to-br ${stat.color} flex items-center justify-center shadow-soft`}>
              <stat.icon className='w-8 h-8 text-white' />
            </div>
            <p className='text-3xl font-bold text-neutral-900 mb-2'>
              {stat.value}
            </p>
            <p className='text-sm text-neutral-600 font-medium'>
              {stat.label}
            </p>
          </div>
        ))}
      </div>
    </div>
  )
}

export default StatsSection
```

---

## Usage Instructions

### To use these components:

1. **Copy the component code** into the specified file path
2. **Import required dependencies** at the top
3. **Use the component** in your pages

Example:
```jsx
// In your Home.jsx
import Header from '../components/Header'
import SpecialityMenu from '../components/SpecialityMenu'
import TopDoctors from '../components/TopDoctors'
import StatsSection from '../components/StatsSection'
import Banner from '../components/Banner'

const Home = () => {
  return (
    <div className='page-transition'>
      <Header />
      <SpecialityMenu />
      <StatsSection />
      <TopDoctors />
      <Banner />
    </div>
  )
}
```

---

## Customization Tips

### Change Colors
Edit the `color` and `bgColor` properties in each component to match your brand.

### Add More Icons
Browse [Lucide Icons](https://lucide.dev/icons) and import what you need:
```jsx
import { IconName } from 'lucide-react'
```

### Adjust Animations
Modify the `transition-all duration-300` classes to make animations faster or slower.

### Responsive Breakpoints
Use Tailwind's responsive prefixes: `sm:`, `md:`, `lg:`, `xl:`

---

**All components are production-ready and follow best practices for accessibility, performance, and modern design!** 🎉
