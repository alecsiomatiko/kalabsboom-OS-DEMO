# Deployment Instructions for VPS

## Environment Variables Setup

When deploying to a VPS, you need to create a `.env.local` file with your actual credentials. Use the `.env.example` file as a template.

### Required Environment Variables

```bash
# Database Configuration
DB_HOST=your_mysql_server_host
DB_PORT=3306
DB_USER=your_database_username
DB_PASSWORD=your_database_password
DB_NAME=your_database_name

# OpenAI API Keys (optional, for AI features)
OPENAI_API_KEY=sk-proj-your_actual_openai_key
NEXT_PUBLIC_OPENAI_API_KEY=sk-your_public_openai_key

# Anthropic API Key (alternative AI provider)
ANTHROPIC_API_KEY=your_anthropic_key

# Next.js Configuration
NEXTAUTH_SECRET=your_secure_random_string
NEXTAUTH_URL=https://yourdomain.com
```

### VPS Deployment Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/alecsiomatiko/kalabsboom-OS-DEMO.git
   cd kalabsboom-OS-DEMO
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create environment file:**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your actual credentials
   nano .env.local
   ```

4. **Build the application:**
   ```bash
   npm run build
   ```

5. **Start the application:**
   ```bash
   npm start
   ```

### Security Notes

- Never commit `.env.local` or any file containing real credentials to version control
- Keep your API keys secure and rotate them regularly
- Use environment variables or secret management systems in production
- Ensure your VPS firewall is properly configured

### Database Setup

Make sure your MySQL database is accessible from your VPS and has the required tables. You can use the scripts in the `database/` folder to set up the schema.

### PM2 Process Manager (Recommended)

For production deployment, use PM2 to manage your Node.js process:

```bash
# Install PM2 globally
npm install -g pm2

# Start the application with PM2
pm2 start npm --name "kalabsboom-os" -- start

# Save PM2 configuration
pm2 save

# Setup PM2 to start on system reboot
pm2 startup
```