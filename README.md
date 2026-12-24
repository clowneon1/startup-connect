# Startup-Connect

## About

Startup-Connect is a platform designed for startups to showcase their ideas, gain visibility, and receive open support from the community. It enables innovators to connect, pitch, and grow with valuable insights and collaborations.

## Features

- **Pitch Your Idea** – Share your startup vision with a wider audience.
- **Gain Visibility** – Get noticed by potential supporters and industry experts.
- **Community Support** – Receive feedback, advice, and connections from like-minded individuals.
- **Collaborate & Grow** – Find partners, mentors, and contributors to refine and expand your project.

## How It Works

1. **Create a Profile** – Set up your startup’s profile with key details and objectives.
2. **Submit a Pitch** – Present your project through a compelling pitch.
3. **Engage with the Community** – Get feedback, insights, and support from peers and experts.
4. **Expand Your Network** – Connect with mentors, partners, and industry leaders.

## Who Can Join?

- Entrepreneurs & Startups
- Industry Experts & Mentors
- Investors & Business Enthusiasts
- Developers, Designers & Contributors

## Get Started

Visit [Startup-Connect](#) to create your profile and start sharing your vision today!

## Run with Docker

1. Copy `.env.example` to `.env` next to `docker-compose.yml` and fill it in. It is never committed or copied into the image.
2. Create the network shared with nginx, if the server does not have it yet: `docker network create app-net`
3. Start it:

```bash
docker compose up -d --build
```

The site is on http://localhost:3005 (set `HOST_PORT` to change it), and nginx on `app-net` reaches it at `http://startup-connect-web:3000`. Run the same command after `git pull` to update.

After changing `.env`, run `docker compose build --no-cache && docker compose up -d`: some values are built into the pages, and Docker does not notice that the file changed.
