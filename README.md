# Video Upload & Streaming Platform 🎬

A modern, full-featured video upload and streaming platform built with Next.js, React, and TypeScript. This application provides a complete solution for video management, content analysis, and trend analytics with a beautiful, responsive user interface.

## ✨ Features

### 📹 Video Management
- **Video Upload**: Drag-and-drop interface for seamless video uploads
- **Video Library**: Browse and manage your uploaded videos with ease
- **Video Player**: Built-in video player for streaming and playback
- **Progress Tracking**: Real-time upload and processing progress monitoring

### 📊 Analytics & Insights
- **Trend Analysis Dashboard**: Visualize customer feedback and content trends
- **Data Analytics**: Comprehensive analysis of video-related metrics
- **Trend Charts**: Interactive charts for trend visualization
- **Detailed Reports**: In-depth data tables with sortable columns

### 🎯 Content Analysis
- **Content Sensitivity Detection**: AI-powered analysis for content sensitivity
- **Issue Detection**: Identify and track common issues and concerns
- **Sentiment Analysis**: Track positive feedback and customer sentiment
- **Real-time Metrics**: Live statistics on reviews, feedback, and engagement

### 🎨 User Interface
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Dark Mode Support**: Built-in theme switcher for light/dark modes
- **Modern Components**: Beautiful UI components powered by Radix UI
- **Accessible**: Fully accessible interface with keyboard navigation

## 🛠️ Tech Stack

### Core Framework
- **Next.js 16** - React framework for production
- **React 19** - UI library
- **TypeScript** - Type-safe JavaScript

### UI & Styling
- **Radix UI** - Comprehensive component library
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Beautiful icon library
- **shadcn/ui** - High-quality React components

### Forms & Validation
- **React Hook Form** - Efficient form handling
- **Zod** - TypeScript-first schema validation

### Additional Libraries
- **next-themes** - Theme management
- **Embla Carousel** - Carousel component
- **Sonner** - Toast notifications
- **date-fns** - Date utility library
- **clsx** - Class name utilities

## 📋 Project Structure

```
video-upload-and-streaming/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Home page
│   ├── dashboard/
│   │   └── page.tsx            # Trend analysis dashboard
│   └── videos/
│       ├── page.tsx            # Videos overview
│       └── library/
│           ├── page.tsx        # Video library
│           └── loading.tsx     # Loading state
├── components/
│   ├── app-shell.tsx           # Main app wrapper
│   ├── video-upload-form.tsx   # Upload component
│   ├── video-player.tsx        # Video player
│   ├── trend-analysis.tsx      # Trend analysis
│   ├── trend-charts.tsx        # Chart visualizations
│   ├── trend-analysis-table.tsx # Data table
│   └── ui/                     # Reusable UI components
├── hooks/
│   ├── use-mobile.ts           # Mobile detection
│   └── use-toast.ts            # Toast notifications
├── lib/
│   ├── ai-agent.ts             # AI analysis logic
│   ├── video-processor.ts      # Video processing
│   ├── mock-data.ts            # Sample data
│   └── utils.ts                # Utility functions
└── public/                     # Static assets
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm, yarn, pnpm, or bun

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/video-upload-and-streaming.git
   cd video-upload-and-streaming
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Run the development server**
   ```bash
   pnpm dev
   # or
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see your application

## 📦 Available Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start the development server |
| `pnpm build` | Build the application for production |
| `pnpm start` | Start the production server |
| `pnpm lint` | Run ESLint to check code quality |

## 🎬 Usage

### Uploading Videos
1. Navigate to the **Videos** section from the sidebar
2. Click on **Upload Video** or use the drag-and-drop area
3. Select a video file from your computer
4. Monitor the upload progress in real-time

### Viewing the Dashboard
1. Go to **Dashboard** to see trend analysis
2. View key metrics:
   - Total reviews and feedback
   - Top issues and concerns
   - Positive feedback percentage
   - Overall statistics
3. Switch between **Chart** and **Data Table** views for different perspectives

### Browsing Video Library
1. Navigate to **Videos → Library**
2. Browse all uploaded videos
3. Click on any video to view details or playback

## 🔧 Configuration

### Next.js Configuration
The project includes a custom `next.config.mjs` with:
- TypeScript build error ignoring (for development flexibility)
- Unoptimized image handling for compatibility

### Tailwind CSS
Configured in `tailwind.config.ts` with custom theme extensions and plugin support.

### PostCSS
Using standard PostCSS with Tailwind and autoprefixer for optimal CSS processing.

## 🎨 Customization

### Theme Customization
The application uses Tailwind CSS. Modify theme colors in `tailwind.config.ts`:
```typescript
theme: {
  extend: {
    colors: {
      // Add your custom colors here
    },
  },
}
```

### Component Styling
All UI components in `/components/ui/` are built with Radix UI and Tailwind CSS, making them easy to customize.

## 📱 Responsive Design

The application is fully responsive with breakpoints:
- **Mobile**: 320px - 640px
- **Tablet**: 641px - 1024px
- **Desktop**: 1025px+

## ♿ Accessibility

- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- Semantic HTML structure
- High contrast mode support

## 🔒 Performance

- ⚡ Optimized bundle size with tree-shaking
- 🎯 Lazy loading for components and images
- 📊 Static generation where possible
- 🔄 Incremental static regeneration (ISR)

## 🚨 Error Handling

The application includes comprehensive error handling:
- Video upload error messages
- Processing failure notifications
- Network error recovery
- Graceful fallbacks

## 🧪 Development

### Code Quality
- ESLint for code linting
- TypeScript for type safety
- Strict mode enabled for better error detection

### Debugging
Use browser DevTools for:
- Component inspection
- Network monitoring
- Performance profiling
- Console debugging

## 📝 Environment Variables

Create a `.env.local` file if needed (currently using defaults):
```bash
# Example if you add backend integration
# NEXT_PUBLIC_API_URL=http://localhost:3000/api
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support, email support@example.com or create an issue in the repository.

## 🙏 Acknowledgments

- [Radix UI](https://www.radix-ui.com/) - Excellent component library
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Next.js](https://nextjs.org/) - React framework
- [shadcn/ui](https://ui.shadcn.com/) - Beautifully designed components
- [Lucide React](https://lucide.dev/) - Icon library

## 📊 Project Stats

- **Latest Version**: 0.1.0
- **Node Version**: 18+
- **Package Manager**: pnpm/npm
- **TypeScript**: Enabled
- **ESLint**: Enabled

## 🗺️ Roadmap

- [ ] Backend API integration
- [ ] User authentication system
- [ ] Advanced video editing capabilities
- [ ] Multiple video format support
- [ ] Batch upload functionality
- [ ] Video sharing and collaboration
- [ ] Advanced analytics and reporting
- [ ] AI-powered content recommendations

## 📞 Contact

- **Author**: Your Name
- **Email**: your.email@example.com
- **GitHub**: [@yourusername](https://github.com/yourusername)

---

**Happy streaming!** 🎉
