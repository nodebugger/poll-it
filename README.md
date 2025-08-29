# Poll It - Next.js Polling Application

A modern, responsive polling application built with Next.js 15, TypeScript, and Tailwind CSS. Create polls, gather opinions, and make decisions together.

## Features

- **User Authentication**: Sign up and sign in functionality
- **Create Polls**: Build custom polls with multiple options and descriptions
- **View Polls**: Browse and participate in community polls
- **Vote System**: Cast votes and see real-time results
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Modern UI**: Built with Shadcn components and Tailwind CSS

## Project Structure

```
src/
├── app/                    # Next.js app directory
│   ├── auth/              # Authentication pages
│   │   ├── login/         # Login page
│   │   └── register/      # Registration page
│   ├── polls/             # Poll-related pages
│   │   ├── create/        # Create new poll page
│   │   └── page.tsx       # View all polls page
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout with navigation
│   └── page.tsx           # Home page
├── components/             # Reusable components
│   ├── auth/              # Authentication components
│   │   ├── LoginForm.tsx  # Login form
│   │   └── RegisterForm.tsx # Registration form
│   ├── layout/            # Layout components
│   │   └── Navigation.tsx # Main navigation
│   ├── polls/             # Poll-related components
│   │   ├── CreatePollForm.tsx # Form for creating polls
│   │   └── PollCard.tsx   # Individual poll display
│   └── ui/                # Base UI components
│       ├── button.tsx     # Button component
│       ├── card.tsx       # Card components
│       └── input.tsx      # Input component
├── lib/                   # Utility functions
│   └── utils.ts           # Common utility functions
├── types/                 # TypeScript type definitions
│   └── index.ts           # App-wide types
└── hooks/                 # Custom React hooks (future use)
```

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd poll-it
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server

## Technology Stack

- **Framework**: Next.js 15 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Components**: Shadcn/ui components
- **Icons**: Lucide React
- **State Management**: React hooks (useState)

## Future Enhancements

- [ ] User profile management
- [ ] Poll categories and tags
- [ ] Real-time updates with WebSockets
- [ ] Advanced analytics and charts
- [ ] Poll sharing and embedding
- [ ] Mobile app (React Native)
- [ ] API endpoints for backend integration
- [ ] Database integration (PostgreSQL/MongoDB)
- [ ] Authentication with NextAuth.js or Clerk

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
