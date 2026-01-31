# 📖 Description

<p align="center">
	<img src="img/homepage.png" alt="Home page" width="600"/>
</p>

**ft_transcendence** is a **full-stack web Single Page Application** (SPA) featuring a **real-time Pong game and various services.**
The website runs through Docker and is compatible with modern browsers like Mozilla Firefox.

This project was developed by three students : Fanny, Pauline and myself.

**Main Features and Tech Stack:**

- **Backend**: Fastify / Node.js
- **Frontend**: Typescript / Tailwind CSS
- **Database**: SQLite / Drizzle ORM
- **Security**: 2FA / JWT / GDPR compliance
- **User management**: authentication, tournaments, multi-user support
- **AI opponent**
- **Multi-language Support**

Players can participate in live Pong games and tournaments against other players.

<p align="center">
	<img src="img/pongmenu.png" alt="Pong menu page" width="300"/>
	<img src="img/matchhistory.png" alt="Match history page" width="300"/>
	<img src="img/ponggame.png" alt="Pong game page" width="290"/>
</p>

**Technical best practices:**

- Implement new features in **Typescript**
- Write **clean, commented and tested code**
- **Review peers' code** and provide constructive feedback
- Follow commits conventions: `feature`, `fix`, `refacto`, etc
- Maintain **technical documentation**
- Participate in **team meetups**

# ⚙️ Installation

**1. Clone the git repository**

```
git clone https://github.com/6jeanne6/ft_transcendence ft_transcendence
```

**2. Go to the project directory**

```
cd ft_transcendence/Code
```

**3. Create a `.env` file. Example:**

```
GITHUB_CLIENT_ID=your_client_id
GITHUB_CLIENT_SECRET=your_client_secret
GITHUB_URL=https://github.com/
GITHUB_API=https://api.github.com/
JWT_SECRET=your_jwt_secret

UNIVERSAL_PASSWORD=Qwerty123!
GMAIL_APP_PASSWORD=your_gmail_password

LOCALHOST=https://localhost:8080/

FAKE_PASSWORD=afakepassword
```

You must place the `.env` file in the same folder as the backend Dockerfile:

<p align="center">
	<img src="img/wherecopyenv.png" alt="Home page" width="140">
</p>

# 💬 Usage

To launch the application :

```
make prod
```
or

```
make dev
```

Open in Mozilla Firefox:
- https://localhost:8080 (production)
- https://localhost:5173 (development)

Enjoy exploring ft_transcendence!

<p align="center">
	<img src="img/myprofile.png" alt="My profile page" width="264"/>
	<img src="img/myfriends.png" alt="My friends page" width="250"/>
	<img src="img/dashboard.png" alt="Dashboard page" width="518"/>
</p>