# StudyHub - Online Learning Platform

A comprehensive online learning platform built with HTML, CSS, and JavaScript. This website provides a complete learning experience with courses, dashboards, user authentication, and more.

## Project Structure

```
php/
├── index.html           # Home page
├── courses.html         # Browse all courses
├── course-detail.html   # Individual course details
├── dashboard.html       # Student dashboard
├── login.html           # Login page
├── signup.html          # Sign up page
├── about.html           # About us page
├── contact.html         # Contact us page
├── styles.css           # Main stylesheet
├── script.js            # JavaScript functionality
└── README.md            # This file
```

## Pages Overview

### 1. **Home Page (index.html)**
- Hero section with call-to-action
- Features showcase
- Popular courses grid
- Statistics section
- Newsletter signup
- Footer with links

### 2. **Courses Page (courses.html)**
- Browse all available courses
- Search functionality
- Filter by category, level, and price
- Sort options (popular, rating, newest, price)
- 12+ course cards with details
- Enroll buttons

### 3. **Course Details (course-detail.html)**
- Detailed course information
- Course curriculum with expandable sections
- Student reviews
- Instructor information
- Pricing and enrollment section
- Course recommendations

### 4. **Student Dashboard (dashboard.html)**
- User profile section
- Overview with statistics
- My Courses with progress tracking
- Learning progress charts
- Certificates earned
- Account settings
- Help & FAQ section

### 5. **Authentication Pages**
- **Login (login.html)**: Email/password login with social options
- **Sign Up (signup.html)**: User registration with validation

### 6. **Additional Pages**
- **About Page**: Company mission, team, statistics, values
- **Contact Page**: Contact form, FAQ, support information

## Features

### Frontend Features
- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Interactive navigation
- ✅ Form validation
- ✅ Search and filtering
- ✅ Smooth animations
- ✅ Progress tracking visualizations
- ✅ Dark mode ready
- ✅ Accessibility features

### Functionality
- **User Authentication**: Login/signup with form validation
- **Dashboard**: Personalized student dashboard with progress tracking
- **Course Filtering**: Search, category, level, and price filters
- **Progress Tracking**: Visual progress bars for enrolled courses
- **Notifications**: Toast notifications for user feedback
- **Local Storage**: Save user sessions and form data
- **Responsive Navigation**: Mobile-friendly navigation menu

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Flexbox, Grid, animations, gradients
- **JavaScript (ES6+)**:
  - DOM manipulation
  - Event handling
  - Local storage management
  - Form validation
  - Dynamic content filtering

## Color Scheme

```css
Primary: #5B21B6 (Purple)
Secondary: #EC4899 (Pink)
Accent: #F59E0B (Amber)
Dark: #1F2937 (Dark Gray)
Light: #F9FAFB (Off White)
```

## Getting Started

### Prerequisites
- A modern web browser
- Text editor (VS Code recommended)

### Installation

1. Clone this repository or download the files
2. Open `index.html` in your web browser
3. Navigate through the pages using the menu

### Running Locally

If you want to run with a local server:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npm install -g http-server
http-server
```

Then visit: `http://localhost:8000`

## Key Classes and IDs

### Navigation
- `.navbar` - Main navigation bar
- `.nav-links` - Navigation links container
- `.btn-login`, `.btn-signup` - Authentication buttons

### Sections
- `.hero` - Hero section
- `.features` - Features section
- `.popular-courses` - Popular courses grid
- `.stats` - Statistics section
- `.dashboard` - Dashboard container
- `.contact-section` - Contact form section

### Dashboard Components
- `.dashboard-sidebar` - Sidebar navigation
- `.dashboard-content` - Main content area
- `.stat-card` - Statistics cards
- `.course-item` - Enrolled course item
- `.progress-bar` - Progress visualization

## JavaScript Functions

### User Session
```javascript
const session = new UserSession();
session.login(email, fullname);
session.logout();
session.isLoggedIn();
```

### Course Enrollment
```javascript
const tracker = new EnrollmentTracker();
tracker.enrollCourse(courseId, courseName);
tracker.updateProgress(courseId, progress);
```

### Notifications
```javascript
showNotification('Message', 'success'); // or 'error'
```

### Form Validation
```javascript
validateEmail(email);
validatePassword(password);
```

## Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## Features Roadmap

- [ ] Backend API integration
- [ ] Payment processing (Stripe/PayPal)
- [ ] Video hosting integration
- [ ] User profile customization
- [ ] Discussion forums
- [ ] Live chat support
- [ ] Student certificates PDF generation
- [ ] Email notifications
- [ ] Mobile app version
- [ ] Real-time progress tracking
- [ ] Peer-to-peer learning
- [ ] Gamification (badges, leaderboards)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- CSS Grid and Flexbox for efficient layouts
- Smooth animations with GPU acceleration
- Lazy loading ready
- Minimal JS dependencies
- Optimized color schemes for readability

## Accessibility

- Semantic HTML structure
- Proper heading hierarchy
- Alt texts for icons/emojis
- Keyboard navigation support
- Color contrast compliance
- ARIA labels where needed

## SEO Optimization

- Meta tags for descriptions
- Semantic HTML tags
- Proper heading structure
- Alt attributes on images
- Clean URL structure
- Open Graph ready

## Customization

### Change Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #5B21B6;
    --secondary-color: #EC4899;
    --accent-color: #F59E0B;
}
```

### Add More Courses
Edit `courses.html` and `index.html`:
```html
<div class="course-card">
    <div class="course-image">🎯</div>
    <h3>Course Title</h3>
    <p>Course description...</p>
    <!-- ... -->
</div>
```

### Customize Dashboard
Edit `dashboard.html`:
- Add more stat cards
- Create new dashboard sections
- Update user profile info

## Troubleshooting

**Styles not loading**: Ensure `styles.css` is in the same directory as HTML files

**Scripts not working**: Check browser console for errors (F12)

**Forms not submitting**: Verify form IDs match JavaScript selectors

**Responsive issues**: Check viewport meta tag in HTML head

## Future Enhancements

1. Database integration (Firebase, MongoDB)
2. User authentication system (JWT)
3. Payment gateway integration
4. Email notifications
5. Advanced analytics
6. AI-powered recommendations
7. Video streaming service
8. Peer review system
9. Live instructor sessions
10. Certificate verification

## File Size Optimization

- HTML: ~50-100KB per page
- CSS: ~45KB (single file)
- JavaScript: ~25KB (single file)
- Total: ~200KB (uncompressed)

## License

This project is available for educational purposes. Feel free to modify and use for your learning platform.

## Support

For issues or questions:
- Email: support@studyhub.com
- Live Chat: Available 24/7 on the website
- FAQ: See contact.html page

## Credits

Built with ❤️ for learners worldwide by StudyHub Team

---

**Version**: 1.0.0  
**Last Updated**: February 2026  
**Author**: StudyHub Development Team
