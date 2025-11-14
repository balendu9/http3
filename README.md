<div align="center">
 
  <h1> Decentralized Web Hosting Platform</h1>
  
  <p>
    A revolutionary platform for hosting websites on the blockchain, ensuring permanent and censorship-resistant web presence.
  </p>


<br />

# Table of Contents

- [Table of Contents](#table-of-contents)
  - [About the Project](#about-the-project)
    - [Screenshots](#screenshots)
    - [Tech Stack](#tech-stack)
    - [Features](#features)
    - [Environment Variables](#environment-variables)
  - [Usage](#usage)
  - [Roadmap](#roadmap)
  - [FAQ](#faq)
  - [:warning: License](#warning-license)

## About the Project

HTTP3 is a revolutionary decentralized web hosting platform that leverages blockchain technology to provide permanent, censorship-resistant website hosting. It combines the power of IPFS (InterPlanetary File System) with smart contracts to create a robust, decentralized infrastructure for the web.

### Screenshots

<div align="center"> 
  <img src="public/images/1.png" alt="screenshot" />
    <img src="public/images/2.png" alt="screenshot" />
     <img src="public/images/3.png" alt="screenshot" />
      <img src="public/images/4.png" alt="screenshot" />
       <img src="public/images/5.png" alt="screenshot" />
</div>

### Tech Stack

<details>
  <summary>Client</summary>
  <ul>
    <li><a href="https://www.typescriptlang.org/">TypeScript</a></li>
    <li><a href="https://nextjs.org/">Next.js</a></li>
    <li><a href="https://reactjs.org/">React.js</a></li>
    <li><a href="https://tailwindcss.com/">TailwindCSS</a></li>
  </ul>
</details>

<details>
  <summary>Server</summary>
  <ul>
    <li><a href="https://www.typescriptlang.org/">TypeScript</a></li>
    <li><a href="https://nextjs.org/">Next.js API Routes</a></li>
    <li><a href="https://www.prisma.io/">Prisma</a></li>
  </ul>
</details>

<details>
<summary>Database</summary>
  <ul>
    <li><a href="https://www.postgresql.org/">PostgreSQL</a></li>
  </ul>
</details>

<details>
<summary>DevOps</summary>
  <ul>
    <li><a href="https://www.docker.com/">Docker</a></li>
  </ul>
</details>

### Features

- Decentralized Deployment: Host websites on the blockchain, ensuring permanent availability.
- Instant Preview & CI/CD: Automatic deployments from GitHub with instant preview links.
- AI Website Generator: Create websites using AI and deploy directly to the blockchain.
- Decentralized Search Engine: Index and search all websites hosted on the platform.
- Analytics & Monitoring: Real-time analytics dashboard and uptime monitoring for your decentralized websites.
- Decentralized CDN: Utilize our decentralized content delivery network for faster and more reliable access.
- Smart Contract Integration: Deploy and interact with smart contracts directly from the platform.
- Token Economy: Earn and stake tokens for hosting and maintaining the network.

### Environment Variables

To run this project, you will need to add the following environment variables to your .env file

`DATABASE_URL`

`PRIVATE_KEY`

`GEMINI_API_KEY`
 

## Usage

1. Connect your Web3 wallet to the platform.
2. Navigate to the Dashboard to deploy a new website or manage existing ones.
3. Use the AI Website Generator to create a website quickly.
4. Deploy your website to the decentralized network.
5. Monitor your website's performance and analytics.
6. Participate in the token economy by staking and earning rewards.

## Roadmap

- [x] Implement basic website deployment
- [x] Integrate with IPFS
- [x] Develop smart contract for storing website metadata
- [ ] Implement token economy
- [ ] Enhance analytics and monitoring features

Contributions are always welcome!

See `contributing.md` for ways to get started.

## FAQ

- How is my website stored on the blockchain?

  - Your website content is stored on IPFS, and the IPFS hash (CID) is stored on the blockchain along with metadata about your website.

- Can I update my website after deployment?
  - Yes, you can update your website content at any time. Each update will create a new IPFS hash, which will be recorded on the blockchain.

## :warning: License

Distributed under the MIT License. See LICENSE.txt for more information.
