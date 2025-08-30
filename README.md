# NextJS x GSAP Page Transitions | Codegrid

A modern, high-performance web application showcasing advanced page transition animations using Next.js 15 and GSAP (GreenSock Animation Platform). This project demonstrates professional-grade smooth transitions, text animations, and interactive elements.

## 🚀 Features

### Core Features
- **Advanced Page Transitions**: Smooth animated overlays with sliding blocks
- **Text Animations**: Character-by-character text splitting and reveal animations
- **Scroll-Triggered Animations**: GSAP ScrollTrigger integration for scroll-based effects
- **Responsive Design**: Mobile-first approach with breakpoint optimizations
- **Performance Optimized**: Efficient animation handling with proper cleanup

### Animation Components
- **PageTransition**: Custom route change detection with animated overlays
- **Copy**: Text animation component with configurable delays and scroll triggers
- **Logo**: SVG-based logo with path drawing animations
- **Navigation**: Fixed navigation with smooth link transitions

### Technical Stack
- **Next.js 15.4.6** with App Router
- **React 19.1.0** with modern hooks
- **GSAP 3.12.2** for professional animations
- **Lenis 1.3.8** for smooth scrolling
- **@gsap/react** for React integration

## 📁 Project Structure

```
component-30/
├── src/
│   ├── app/
│   │   ├── layout.js          # Root layout with PageTransition wrapper
│   │   ├── page.js            # Home page with animated text
│   │   ├── archive/page.js    # Archive page
│   │   ├── contact/page.js    # Contact page
│   │   ├── globals.css        # Global styles and animations
│   │   └── favicon.ico
│   └── components/
│       ├── PageTransition.jsx # Main transition component
│       ├── Copy.jsx           # Text animation component
│       ├── Nav.jsx            # Navigation component
│       └── Logo.jsx           # SVG logo component
├── public/                    # Static assets
├── package.json              # Dependencies and scripts
├── next.config.mjs           # Next.js configuration
└── README.md                 # This file
```

## 🛠️ Installation

### Prerequisites
- **Node.js** 18.17 or later
- **npm** 9.0 or later (or yarn/pnpm)

### Local Development Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-30
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

## 🎯 Usage

### Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run linting
npm run lint
```

### Environment Variables

Create a `.env.local` file in the root directory for any environment-specific configurations:

```env
# Example environment variables (if needed)
NEXT_PUBLIC_API_URL=your_api_url_here
```

## 🚀 Deployment

### Vercel (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **Deploy to Vercel**
   ```bash
   vercel
   ```

3. **Follow the prompts** to connect your repository and deploy.

### Other Platforms

#### Netlify
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `.next`
4. Deploy

#### Railway
1. Connect your repository to Railway
2. Set build command: `npm run build`
3. Set start command: `npm start`
4. Deploy

#### DigitalOcean App Platform
1. Connect your repository
2. Set build command: `npm run build`
3. Set run command: `npm start`
4. Deploy

### Manual Server Deployment

#### Prerequisites
- **Node.js** 18.17+ on your server
- **PM2** (recommended for process management)
- **Nginx** (for reverse proxy)

#### Deployment Steps

1. **Clone and install on server**
   ```bash
   git clone <repository-url>
   cd component-30
   npm install
   npm run build
   ```

2. **Install PM2 globally**
   ```bash
   npm install -g pm2
   ```

3. **Start the application with PM2**
   ```bash
   pm2 start npm --name "nextjs-gsap-app" -- start
   ```

4. **Save PM2 configuration**
   ```bash
   pm2 save
   pm2 startup
   ```

5. **Configure Nginx (optional but recommended)**
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

## 📦 Dependencies

### Production Dependencies
```json
{
  "@gsap/react": "^2.1.2",    // GSAP React integration
  "gsap": "^3.12.2",          // GreenSock Animation Platform
  "lenis": "^1.3.8",          // Smooth scrolling library
  "next": "15.4.6",           // React framework
  "react": "19.1.0",          // React library
  "react-dom": "19.1.0"       // React DOM
}
```

### Development Dependencies
- **ESLint**: Code linting
- **Next.js built-in tools**: TypeScript support, optimization

## 🎨 Customization

### Styling
- **Global styles**: Modify `src/app/globals.css`
- **Color scheme**: Update CSS custom properties
- **Typography**: Change font imports and family declarations

### Animations
- **Page transitions**: Modify `PageTransition.jsx`
- **Text animations**: Adjust `Copy.jsx` parameters
- **Timing**: Update GSAP duration and easing values

### Content
- **Pages**: Edit files in `src/app/`
- **Components**: Modify components in `src/components/`
- **Assets**: Replace files in `public/`

## 🔧 Configuration

### Next.js Configuration (`next.config.mjs`)
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Add your custom configuration here
};

export default nextConfig;
```

### GSAP Configuration
GSAP plugins are registered in `Copy.jsx`:
```javascript
gsap.registerPlugin(SplitText, ScrollTrigger);
```

## 🐛 Troubleshooting

### Common Issues

1. **Build Errors**
   - Ensure Node.js version is 18.17+
   - Clear `.next` folder and reinstall dependencies
   - Check for TypeScript errors

2. **Animation Performance**
   - Reduce animation complexity on mobile
   - Use `will-change` CSS property sparingly
   - Monitor memory usage with GSAP cleanup

3. **Deployment Issues**
   - Verify build command works locally
   - Check environment variables
   - Ensure all dependencies are in `package.json`

### Performance Optimization

1. **Bundle Size**
   - Use dynamic imports for heavy components
   - Optimize images with Next.js Image component
   - Enable compression in production

2. **Animation Performance**
   - Use `transform` and `opacity` for animations
   - Avoid animating layout-triggering properties
   - Implement proper cleanup in useEffect

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the documentation
- Review the code comments

## 🔗 Related Projects

This workspace also contains additional demo projects:
- `cg-karim-saab-scroll-animation/` - Scroll-based animations
- `cg-navigate-scroll-animated-text-javascript/` - Animated text navigation
- `cg-playable-objects/` - Interactive playable objects

---

**Built with ❤️ using Next.js and GSAP**
