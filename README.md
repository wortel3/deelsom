# Langdeling Oefening (Long Division Practice App)

An interactive educational web application for teaching Grade 3 students long division in Afrikaans, using the "family method" mnemonic device.

## Features

- **Interactive Learning**: Step-by-step guided long division practice
- **Family Mnemonic**: Uses family members (Pappa, Mamma, Sussie, Boetie) to remember division steps:
  - 👨‍🦰 Pappa (Divide)
  - 👩‍🦰 Mamma (Multiply)
  - 👧 Sussie (Subtract)
  - 👦 Boetie (Bring down)
- **Visual Feedback**: Animated responses for correct/incorrect answers
- **Random Problem Generation**: Creates new division problems automatically
- **Responsive Design**: Works on desktop and mobile devices
- **No Dependencies**: Pure HTML/CSS/JavaScript with Tailwind CDN

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS (via CDN)
- **Hosting**: Netlify
- **Language**: Afrikaans

## Deployment to Netlify

### Option 1: Via Netlify UI (Recommended)

1. Push this repository to GitHub
2. Log in to [Netlify](https://netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Choose GitHub and select this repository
5. Configure build settings:
   - **Build command**: Leave empty or use `echo 'No build required'`
   - **Publish directory**: `.` (root directory)
6. Click "Deploy site"

### Option 2: Via Netlify CLI

```bash
# Install Netlify CLI globally
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy the site
netlify deploy --prod
```

### Option 3: Drag and Drop

1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag the entire project folder
3. Your site will be deployed instantly

## Local Development

Simply open `index.html` in a web browser:

```bash
open index.html
```

Or use a local server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (with http-server)
npx http-server
```

Then navigate to `http://localhost:8000`

## Security Features

The application includes production-ready security headers configured in `netlify.toml`:

- **X-Frame-Options**: Prevents clickjacking attacks
- **X-Content-Type-Options**: Prevents MIME type sniffing
- **Content-Security-Policy**: Restricts resource loading
- **X-XSS-Protection**: Enables browser XSS protection
- **Referrer-Policy**: Controls referrer information
- **Permissions-Policy**: Restricts browser features

## Project Structure

```
deelsom/
├── index.html          # Main application file
├── netlify.toml        # Netlify configuration and security headers
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## How the App Works

1. **Start**: Click "Begin" to start the division problem
2. **Pappa (Divide)**: Enter how many times the divisor goes into the current number
3. **Mamma (Multiply)**: Calculate the product of your answer and the divisor
4. **Sussie (Subtract)**: Subtract the product from the current number
5. **Boetie (Bring down)**: Automatically brings down the next digit
6. Repeat steps 2-5 until complete

## Educational Value

- Reinforces division concepts through repetition
- Visual tracking of the long division process
- Immediate feedback on answers
- Mnemonic device helps students remember the steps
- Builds confidence through progressive practice

## Browser Compatibility

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

MIT License - Feel free to use and modify for educational purposes.

## Author

Gerhard (wortel3)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
