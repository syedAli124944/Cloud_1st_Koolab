<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Huawei Cloud Lab: Deploying an Enterprise Web</title>
  <style>
    :root {
      --primary: #c7000b;
      --text: #1f2937;
      --muted: #6b7280;
      --bg-code: #f3f4f6;
      --border: #e5e7eb;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      color: var(--text);
      line-height: 1.6;
      max-width: 850px;
      margin: 0 auto;
      padding: 40px 30px;
    }
    header {
      border-bottom: 3px solid var(--primary);
      padding-bottom: 16px;
      margin-bottom: 28px;
    }
    h1 {
      margin: 0 0 8px 0;
      font-size: 26px;
      color: #111827;
    }
    .meta {
      font-size: 14px;
      color: var(--muted);
    }
    h2 {
      font-size: 20px;
      color: #111827;
      margin-top: 32px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
    }
    h3 {
      font-size: 16px;
      color: #374151;
      margin-top: 20px;
      margin-bottom: 8px;
    }
    p, li {
      font-size: 14px;
    }
    ul, ol {
      padding-left: 22px;
    }
    code {
      font-family: Consolas, Monaco, "Courier New", monospace;
      background: var(--bg-code);
      padding: 2px 5px;
      border-radius: 4px;
      font-size: 13px;
    }
    pre {
      background: #1e293b;
      color: #f8fafc;
      padding: 12px 16px;
      border-radius: 6px;
      overflow-x: auto;
      font-size: 13px;
      line-height: 1.45;
    }
    pre code {
      background: transparent;
      padding: 0;
      color: inherit;
    }
    .note {
      background: #fef2f2;
      border-left: 4px solid var(--primary);
      padding: 10px 14px;
      font-size: 13px;
      margin: 14px 0;
      border-radius: 0 4px 4px 0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 14px 0;
      font-size: 14px;
    }
    th, td {
      border: 1px solid var(--border);
      padding: 8px 12px;
      text-align: left;
    }
    th {
      background: #f9fafb;
      font-weight: 600;
    }
    @media print {
      body {
        padding: 0;
        max-width: 100%;
      }
      pre {
        background: #f3f4f6 !important;
        color: #111827 !important;
        border: 1px solid #d1d5db;
      }
      h2 {
        page-break-after: avoid;
      }
      pre, table, .note {
        page-break-inside: avoid;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Huawei Cloud Lab: Deploying an Enterprise Web</h1>
    <div class="meta">
      <strong>Region:</strong> AP-Singapore &nbsp;|&nbsp;
      <strong>Difficulty:</strong> Beginner &nbsp;|&nbsp;
      <strong>Duration:</strong> ~1.5 Hours
    </div>
  </header>

  <h2>1. Overview</h2>
  <p>This lab demonstrates how to deploy a scalable, highly available enterprise WordPress website on Huawei Cloud meeting two core architectural requirements:</p>
  <ol>
    <li><strong>Decoupled Tier Architecture:</strong> Database nodes and web service nodes are deployed separately.</li>
    <li><strong>Elasticity:</strong> Web server instances (ECSs) are automatically added or removed as incoming traffic changes.</li>
  </ol>

  <h3>Products &amp; Services Used</h3>
  <ul>
    <li><strong>Elastic Cloud Server (ECS)</strong> – Web application servers</li>
    <li><strong>Relational Database Service (RDS)</strong> – Managed MySQL 8.0 database</li>
    <li><strong>Elastic Load Balance (ELB)</strong> – Traffic distribution across web servers</li>
    <li><strong>Elastic IP (EIP)</strong> – Public internet access</li>
    <li><strong>Cloud Eye (CES)</strong> – Resource monitoring and alerting</li>
    <li><strong>Virtual Private Cloud (VPC) &amp; Security Groups</strong> – Network isolation and access control</li>
    <li><strong>Image Management Service (IMS)</strong> – Custom system disk image creation</li>
    <li><strong>Auto Scaling (AS)</strong> – Dynamic scaling of backend web servers</li>
  </ul>

  <h2>2. Prerequisites</h2>
  <ol>
    <li>Click <strong>Exercise Interface</strong> in the lab portal.</li>
    <li>Click <strong>One-Click Login</strong> to access the temporary Huawei Cloud console.</li>
  </ol>
  <div class="note">
    <strong>Note:</strong> Do not use your personal Huawei Cloud account credentials. All lab resources are automatically released when the timer expires or you exit the exercise.
  </div>

  <h2>3. Phase 1: Infrastructure Setup</h2>

  <h3>3.1 Create a Virtual Private Cloud (VPC)</h3>
  <p>Navigate to <strong>Service List &gt; Networking &gt; Virtual Private Cloud</strong> and click <strong>Create VPC</strong>:</p>
  <ul>
    <li><strong>Region:</strong> <code>AP-Singapore</code></li>
    <li><strong>Name:</strong> <code>vpc-mp</code> (customizable)</li>
    <li><strong>Other settings:</strong> Retain defaults</li>
  </ul>

  <h3>3.2 Create and Configure a Security Group</h3>
  <p>Navigate to <strong>Network Console &gt; Access Control &gt; Security Groups</strong>, create a security group, open <strong>Inbound Rules</strong>, and click <strong>Fast-Add Rule</strong>:</p>
  <ul>
    <li><strong>Protocol &amp; Port:</strong> <code>22, 3389, 80, 443, 8080, 3306</code></li>
    <li><strong>Source (IP Address):</strong> <code>0.0.0.0/0</code></li>
  </ul>

  <h3>3.3 Purchase an Elastic Cloud Server (ECS)</h3>
  <p>Navigate to <strong>Service List &gt; Compute &gt; Elastic Cloud Server</strong> and click <strong>Buy ECS</strong>:</p>
  <ul>
    <li><strong>Billing Mode:</strong> Pay-per-use</li>
    <li><strong>Region / AZ:</strong> <code>AP-Singapore</code> / Random</li>
    <li><strong>Architecture &amp; Specs:</strong> x86, General computing (<code>s6.small.1</code>, <code>1 vCPU | 1 GB</code>)</li>
    <li><strong>Image:</strong> Public image, <code>CentOS 7.6 64bit (40 GB)</code></li>
    <li><strong>System Disk:</strong> High I/O, <code>40 GB</code></li>
    <li><strong>Network:</strong> Select <code>vpc-mp</code> and the security group created above</li>
    <li><strong>EIP:</strong> Auto assign, Dynamic BGP, Billed by Bandwidth, <code>2 Mbit/s</code></li>
    <li><strong>ECS Name:</strong> <code>ecs-mp</code> (customizable)</li>
    <li><strong>Login Mode:</strong> Password (e.g., <code>Huawei@123!</code>)</li>
    <li><strong>Cloud Backup and Recovery:</strong> Not required</li>
  </ul>

  <h3>3.4 Purchase an RDS DB Instance</h3>
  <p>Navigate to <strong>Service List &gt; Database &gt; Relational Database Service</strong> and click <strong>Buy DB Instance</strong>:</p>
  <ul>
    <li><strong>Billing Mode:</strong> Pay-per-use</li>
    <li><strong>Region:</strong> <code>AP-Singapore</code></li>
    <li><strong>DB Engine &amp; Type:</strong> <code>MySQL 8.0</code>, <code>Primary/Standby</code>, <code>Cloud SSD</code></li>
    <li><strong>Performance Specs:</strong> <code>2 vCPUs | 4 GB</code></li>
    <li><strong>Network &amp; Security:</strong> Select <code>vpc-mp</code> and the same security group</li>
    <li><strong>Password:</strong> Set a root password (e.g., <code>Huawei!@#$</code>)</li>
    <li><strong>Post-Creation:</strong> Wait 6–10 minutes until ready, then click the instance name to note its <strong>floating IP address</strong> (and port).</li>
  </ul>

  <h2>4. Phase 2: LAMP Stack &amp; WordPress Deployment</h2>

  <h3>4.1 Install and Configure LAMP</h3>
  <p>In the ECS console, click <strong>Remote Login</strong> on <code>ecs-mp</code>, log in via VNC as <code>root</code>, and run:</p>
  <ol>
    <li><strong>Install Apache, PHP, and MySQL client packages:</strong>
      <pre><code>yum install -y httpd php php-fpm php-mysql mysql</code></pre>
    </li>
    <li><strong>Configure Apache (<code>httpd.conf</code>):</strong>
      <pre><code>vim /etc/httpd/conf/httpd.conf</code></pre>
      <p>Jump to the end (<code>Shift+G</code>), enter insert mode (<code>i</code>), add the line below, then save and exit (<code>Esc</code>, <code>:wq</code>, <code>Enter</code>):</p>
      <pre><code>ServerName localhost:80</code></pre>
    </li>
    <li><strong>Download and extract WordPress 4.9.10:</strong>
      <pre><code>wget -c https://edu-res.hc-cdn.cn/sharedata/hdinnovation/sandbox/lab2024/20220731/wordpress-4.9.10.tar.gz
tar -zxvf wordpress-4.9.10.tar.gz -C /var/www/html
chmod -R 777 /var/www/html</code></pre>
    </li>
    <li><strong>Start and enable web services at boot:</strong>
      <pre><code>systemctl start httpd.service
systemctl start php-fpm.service
systemctl enable httpd
systemctl enable php-fpm</code></pre>
    </li>
    <li><strong>Verify service status (both should show <code>active (running)</code>):</strong>
      <pre><code>systemctl status httpd
systemctl status php-fpm</code></pre>
    </li>
    <li><strong>Verify via browser:</strong> Open <code>http://&lt;ECS_EIP&gt;</code> to confirm the Apache/LAMP test page loads.</li>
  </ol>

  <h3>4.2 Create the WordPress Database</h3>
  <ol>
    <li>In the RDS console, click <strong>Log In</strong> on your MySQL instance.</li>
    <li>Log in as <code>root</code> with your RDS password. Enable <strong>Remember Password</strong>, <strong>Collect Metadata Periodically</strong>, and <strong>Show Executed SQL Statements</strong>.</li>
    <li>Go to <strong>SQL Operations &gt; SQL Query</strong>, clear the SQL window, and execute:
      <pre><code>CREATE DATABASE wordpress;</code></pre>
    </li>
  </ol>

  <h3>4.3 Install WordPress</h3>
  <ol>
    <li>Open a browser and navigate to <code>http://&lt;ECS_EIP&gt;/wordpress</code></li>
    <li>Click <strong>Let's go!</strong> and enter:
      <ul>
        <li><strong>Database Name:</strong> <code>wordpress</code></li>
        <li><strong>Username:</strong> <code>root</code></li>
        <li><strong>Password:</strong> Your RDS password</li>
        <li><strong>Database Host:</strong> <code>&lt;RDS_Floating_IP&gt;:&lt;Port&gt;</code></li>
        <li><strong>Table Prefix:</strong> Default (<code>wp_</code>)</li>
      </ul>
    </li>
    <li>Click <strong>Submit &gt; Run the installation</strong>.</li>
    <li>Configure your <strong>Site Title</strong>, <strong>Username</strong>, <strong>Password</strong>, and <strong>Email</strong>, then click <strong>Install WordPress</strong> and log in.</li>
  </ol>

  <h2>5. Phase 3: Achieving High Availability</h2>

  <h3>5.1 Create a Shared Load Balancer (ELB)</h3>
  <p>Navigate to <strong>Service List &gt; Networking &gt; Elastic Load Balance</strong> and click <strong>Buy Elastic Load Balancer</strong>:</p>
  <ul>
    <li><strong>Type:</strong> Shared load balancer</li>
    <li><strong>Region:</strong> <code>AP-Singapore</code></li>
    <li><strong>Name:</strong> <code>elb-mp</code> (customizable)</li>
    <li><strong>Network Type:</strong> Public network (<code>vpc-mp</code> and its subnet)</li>
    <li><strong>EIP:</strong> New EIP, Dynamic BGP, Bandwidth <code>2 Mbit/s</code></li>
  </ul>
  <p>Once the ELB state is <strong>Running</strong>, click its name, go to <strong>Listeners &gt; Add Listener</strong>, and configure:</p>
  <ul>
    <li><strong>Name:</strong> <code>listener-mp</code></li>
    <li><strong>Protocol / Port:</strong> Retain defaults (HTTP / 80)</li>
    <li><strong>Backend Server Group:</strong> Retain defaults</li>
    <li><strong>Health Check:</strong> Disabled</li>
  </ul>

  <h3>5.2 Create a Private System Disk Image (IMS)</h3>
  <ol>
    <li>In the ECS console, stop <code>ecs-mp</code> (<strong>More &gt; Stop</strong>).</li>
    <li>Navigate to <strong>Service List &gt; Compute &gt; Image Management Service</strong> and click <strong>Create Image</strong>:
      <ul>
        <li><strong>Type:</strong> System disk image</li>
        <li><strong>Source:</strong> <code>ecs-mp</code></li>
        <li><strong>Name:</strong> <code>ims-mp</code> (customizable)</li>
      </ul>
    </li>
    <li>Submit and wait until the image status is <strong>Normal</strong>.</li>
    <li>Return to the ECS console and <strong>Start</strong> <code>ecs-mp</code>.</li>
  </ol>

  <h3>5.3 Configure Auto Scaling (AS)</h3>
  <p>Navigate to <strong>Service List &gt; Compute &gt; Auto Scaling</strong>:</p>
  <ol>
    <li><strong>Create AS Configuration:</strong> Select <code>ims-mp</code> and your security group. Set <strong>EIP</strong> to <strong>Do not use</strong>.</li>
    <li><strong>Create AS Group:</strong> Bind the AS configuration and associate it with <code>elb-mp</code> (and its backend server group).</li>
    <li><strong>Add AS Policies</strong> (under <strong>View AS Policy &gt; Add AS Policy</strong>):
      <table>
        <thead>
          <tr>
            <th>Policy Action</th>
            <th>Metric</th>
            <th>Condition</th>
            <th>Scaling Action</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>Scale Out</strong></td>
            <td>CPU Usage (Max.)</td>
            <td><code>&gt;= 60%</code></td>
            <td>Add <code>1</code> instance</td>
          </tr>
          <tr>
            <td><strong>Scale In</strong></td>
            <td>CPU Usage (Avg.)</td>
            <td><code>&lt;= 20%</code></td>
            <td>Reduce <code>1</code> instance</td>
          </tr>
        </tbody>
      </table>
    </li>
    <li><strong>Verify:</strong> Wait ~2 minutes and confirm that the AS group automatically provisions backend ECS instances and registers them inside <code>elb-mp</code>'s backend server group.</li>
  </ol>

  <h2>6. Phase 4: Visiting the Website</h2>
  <p>Open a browser on your local machine and navigate to:</p>
  <pre><code>http://&lt;ELB_EIP&gt;/wordpress/</code></pre>
  <p>If the WordPress site loads successfully, public traffic is properly routed through the Elastic Load Balancer to the auto-scaled backend ECS pool connected to RDS.</p>

  <h2>7. Phase 5: Monitoring Resources (Optional)</h2>
  <p>Navigate to <strong>Service List &gt; Management &amp; Governance &gt; Cloud Eye</strong>:</p>
  <ul>
    <li><strong>Overview:</strong> View aggregate resource health and alarm statistics.</li>
    <li><strong>Alarm Management &gt; Alarm Records:</strong> Track and troubleshoot triggered service alarms.</li>
    <li><strong>Server Monitoring &gt; Elastic Cloud Server:</strong> Inspect detailed CPU, memory, and network metrics for individual ECS instances.</li>
  </ul>

</body>
</html>
