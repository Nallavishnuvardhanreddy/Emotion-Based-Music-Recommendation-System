# EmotionMusic - AI-Powered Music Recommendations

EmotionMusic is an innovative web application that uses AI-powered facial emotion detection to recommend music that matches your current mood. The app analyzes your facial expressions in real-time and suggests songs from both English and Hindi catalogs.

## Features

- **Real-time Emotion Detection**: Uses face-api.js to analyze facial expressions
- **Music Recommendations**: Curated playlists for different emotions (happy, sad, angry, neutral, surprised)
- **Multi-language Support**: English and Hindi music recommendations
- **Streaming Integration**: Direct links to YouTube and Spotify
- **User Authentication**: Secure user accounts with Supabase
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS
- **UI Components**: shadcn/ui
- **Authentication**: Supabase Auth
- **Database**: Supabase PostgreSQL
- **AI/ML**: face-api.js for emotion detection
- **Deployment**: Netlify

## Getting Started

### Prerequisites

- Node.js 18+ 
- A Supabase account
- A modern web browser with camera access

### Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up Supabase:
   - Create a new project at [supabase.com](https://supabase.com)
   - Go to Settings → API to get your project URL and anon key
   - Update the `.env` file with your credentials

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:5173](http://localhost:5173) in your browser

## Supabase Setup

The application requires a Supabase project with the following setup:

### Database Schema

The app uses a `profiles` table that's automatically created when users sign up:

```sql
CREATE TABLE profiles (
  id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email text NOT NULL,
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now(),
  last_emotion text,
  last_song text
);
```

### Authentication

- Email/password authentication is enabled
- Row Level Security (RLS) is enabled on all tables
- Users can only access their own data

## Usage

1. **Sign Up/Login**: Create an account or log in to access the dashboard
2. **Camera Permission**: Allow camera access when prompted
3. **Emotion Detection**: Look at the camera - the AI will detect your emotion
4. **Music Recommendations**: Browse recommended songs based on your detected emotion
5. **Play Music**: Click YouTube or Spotify buttons to play songs

## Deployment

The app is configured for easy deployment on Netlify:

1. Build the project:
   ```bash
   npm run build
   ```

2. Deploy to Netlify (or your preferred hosting platform)

3. Set environment variables in your hosting platform:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`

## Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, please open an issue on GitHub or contact the development team.