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

<h2>Requirements</h2>
<p>Before running the projects, make sure you have the following installed:</p>
<ul>
  <li><strong>.NET 8 SDK</strong> (for the backend API) - You can download it from: <a href="https://dotnet.microsoft.com/download" target="_blank">https://dotnet.microsoft.com/download</a></li>
  <li><strong>Node.js</strong> (for the React frontend) - Download it from: <a href="https://nodejs.org/" target="_blank">https://nodejs.org/</a></li>
  <li><strong>npm</strong> or <strong>yarn</strong> (to install React dependencies) - npm is included with Node.js by default.</li>
</ul>

<h2>Running the Backend (CalculatorAPI)</h2>
<p>Follow these steps to run the backend API, which is built using .NET 8.</p>

<h3>1. Clone the repository</h3>
<pre><code>git clone https://github.com/paolinellih/Redington.git
cd API/CalculatorAPI</code></pre>

<h3>2. Restore dependencies</h3>
<p>Run the following command to restore the necessary NuGet packages for the backend:</p>
<pre><code>dotnet restore</code></pre>

<h3>3. Build the project</h3>
<p>Now, build the .NET 8 project using the following command:</p>
<pre><code>dotnet build</code></pre>

<h3>4. Certificate for https</h3>
<p>To create a certificate, run:</p>
<pre><code>dotnet dev-certs https --trust</code></pre>

<h3>5. Set the Environment Variable for ASPNETCORE_URLS</h3>
<p>For Windows (in PowerShell), run:</p>
<pre><code>$env:ASPNETCORE_URLS="https://localhost:44300;http://localhost:5000"</code></pre>

<p>For Linux/macOS (in Terminal), run:</p>
<pre><code>export ASPNETCORE_URLS="https://localhost:44300;http://localhost:5000"</code></pre>

<h3>6. Run the API</h3>
<p>To start the backend API, run:</p>
<pre><code>dotnet run</code></pre>
<p>This will start the API locally. By default, it should be running at <strong>https://localhost:44300</strong>.</p>

<h2>Running the Frontend (CalculatorAPP)</h2>
<p>The front-end project is a React app built with Vite. Here’s how to run it.</p>

<h3>1. Navigate to the frontend directory</h3>
<pre><code>cd ../../APP/CalculatorAPP</code></pre>

<h3>2. Install dependencies</h3>
<p>Install all the required dependencies using npm:</p>
<pre><code>npm install</code></pre>
<p>Or if you're using Yarn:</p>
<pre><code>yarn install</code></pre>

<h3>3. Start the development server</h3>
<p>Once the dependencies are installed, start the React development server using:</p>
<pre><code>npm run dev</code></pre>
<p>Or with Yarn:</p>
<pre><code>yarn dev</code></pre>
<p>This will start the frontend app, typically running at <strong>http://localhost:3000</strong> or <strong>http://localhost:5173</strong>.</p>

<h3>4. Set the API URL</h3>
<p>Ensure that the frontend is correctly pointing to the backend API. Open the <code>.env</code> file in the <code>CalculatorAPP</code> directory and ensure the API URL is set to:</p>
<pre><code>VITE_CALCULATOR_API_URL=https://localhost:44300</code></pre>
<p>This should match the URL of the running backend API.</p>

<h2>Testing the Backend API</h2>
<p>To run unit tests for the backend API, you can use the following command:</p>
<pre><code>dotnet test</code></pre>
<p>This will execute all the unit tests in the <code>CalculatorAPI.UnitTest</code> project.</p>

<h2>Troubleshooting</h2>
<ul>
  <li><strong>Backend Not Starting:</strong> Ensure that the .NET 8 SDK is correctly installed and the necessary dependencies have been restored.</li>
  <li><strong>Frontend Not Starting:</strong> Make sure that <code>npm install</code> or <code>yarn install</code> was run successfully and that the Vite server started without errors.</li>
  <li><strong>CORS Issues:</strong> If you're encountering CORS issues, make sure your backend API allows cross-origin requests from the frontend, or use a proxy in your React app's <code>vite.config.js</code>.</li>
</ul>
