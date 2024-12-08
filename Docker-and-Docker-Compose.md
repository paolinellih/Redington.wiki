<h1>Redington Project</h1>

<p>This repository contains two main projects:</p>
<ul>
  <li><strong>API/CalculatorAPI</strong> - A backend API built with .NET 8 (including Business, Data, and UnitTest layers)</li>
  <li><strong>APP/CalculatorAPP</strong> - A frontend application built with React.js using Vite.</li>
</ul>

<h2>Project Structure</h2>
<p>The repository is organized as follows:</p>
<pre><code>Redington/
├── API/
│   ├── CalculatorAPI/          # .NET 8 API Project
│   ├── CalculatorAPI.Business/ # Business logic layer
│   ├── CalculatorAPI.Data/     # Data access layer
│   └── CalculatorAPI.UnitTest/ # Unit tests
└── APP/
    └── CalculatorAPP/          # React.js frontend with Vite
</code></pre>

<p>This guide will walk you through the steps needed to clone the repository, set up the environment, and run both the API and React frontend using Docker and Docker Compose.</p>

<h2>Prerequisites</h2>
<p>Before getting started, ensure you have the following installed on your machine:</p>
<ul>
  <li><strong>Docker Desktop</strong> (with Docker Compose enabled).</li>
  <li><strong>Git</strong> (to clone the repository).</li>
</ul>

<h1>Running the Project with Docker and Docker Compose</h1>

<h2>1. Clone the Repository</h2>
<p>Start by cloning the repository to your local machine using Git:</p>
<pre><code>git clone <repository_url>
cd <repository_name></code></pre>

<h2>2. Build and Run with Docker Compose</h2>

<h3>2.1 Ensure Docker is Running</h3>
<p>Make sure that Docker Desktop is up and running on your machine. You can verify this by opening Docker Desktop or running <code>docker --version</code> in your terminal.</p>

<h3>2.2 Build and Start the Containers</h3>
<p>Once you have cloned the repository, navigate to the root directory of the project where the <code>docker-compose.yml</code> file is located. Run the following command to build and start both the API and React app containers:</p>
<pre><code>docker-compose up --build</code></pre>
<p>This command performs the following:</p>
<ul>
  <li><strong>Builds</strong> both the .NET API and the React application Docker images.</li>
  <li><strong>Starts</strong> both the API and frontend services as containers, as defined in the <code>docker-compose.yml</code> file.</li>
</ul>

<h3>2.3 Access the Application</h3>
<p>Once the containers are up and running, you can access the following services:</p>
<ul>
  <li><strong>React Application:</strong> <a href="http://localhost:3000" target="_blank">http://localhost:3000</a></li>
  <li><strong>.NET API:</strong> <a href="http://localhost:5000" target="_blank">http://localhost:5000</a></li>
</ul>
<p>The React app is configured to communicate with the API via Docker's internal network.</p>

<h2>3. Stopping the Containers</h2>
<p>To stop the running containers, use the following command:</p>
<pre><code>docker-compose down</code></pre>
<p>This will stop the containers but keep the images and volumes intact. If you also want to remove the images, you can use the <code>--rmi all</code> flag:</p>
<pre><code>docker-compose down --rmi all</code></pre>

<h2>Conclusion</h2>
<p>By following this guide, a new developer or team member should be able to clone the repository and easily run both the API and React frontend in Docker containers using Docker Compose. This setup ensures an isolated environment for development while simplifying the process of getting both services up and running.</p>

