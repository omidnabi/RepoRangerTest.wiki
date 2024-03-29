<h1>High-Level Design Documentation for RepoRanger</h1>

<h2>Overview</h2>
<p>RepoRanger is a Qt/C++ application designed for continuous monitoring and management of GitHub repository updates. It utilizes the Qt framework's capabilities for network operations, file I/O, and periodic tasks through <code>QTimer</code>. The application is configured via JSON files, enabling specific targeting of repositories, branches, and defining operational parameters such as the frequency of update checks.</p>

<h2>Directory Structure</h2>
<pre>
RepoRanger/
├── build.bat            # Batch file for building the project on Windows
├── build.sh             # Shell script for building the project on Unix-like systems
├── CMakeLists.txt       # CMake configuration for building the project
├── configparser.cpp     # Implementation of the configuration parser
├── configparser.h       # Header for the configuration parser
├── main.cpp             # Entry point of the application
├── managerConfig.json   # Configuration file specifying operational parameters
├── repohandler.cpp      # Implements repository handling logic
└── repohandler.h        # Header for the repository handler
</pre>

<h2>Components</h2>

<h3>ConfigParser</h3>
<p><code>ConfigParser</code> is a crucial component responsible for parsing JSON configuration files into structured data. It supports loading two types of configurations:</p>
<ul>
  <li><strong>ManagerConfig</strong>: Contains global settings, including the GitHub repository URL, branch, script paths, and check frequency.</li>
  <li><strong>ProjectConfig</strong>: Holds project-specific settings, which could include flags like <code>canRestart</code>.</li>
</ul>

<h3>RepoHandler</h3>
<p><code>RepoHandler</code> acts as the core operational class, interfacing with Git repositories based on settings parsed by <code>ConfigParser</code>. It checks for updates at intervals defined in the <code>ManagerConfig</code> and executes scripts or other actions in response to detected changes.</p>

<h2>Build Process</h2>
<p>The build process can be initiated via <code>build.sh</code> on Unix-like systems or <code>build.bat</code> on Windows. These scripts ensure a clean build environment by deleting and recreating the build directory before invoking CMake to configure and build the project.</p>

<h2>Operation</h2>
<ol>
  <li><strong>Initialization</strong>: On startup, RepoRanger loads the configuration from <code>managerConfig.json</code> using <code>ConfigParser</code>.</li>
  <li><strong>Monitoring</strong>: Using a <code>QTimer</code>, RepoRanger periodically checks for repository updates based on the loaded configuration.</li>
</ol>
