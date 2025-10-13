# Web Servers: Importance and Popular Options

A web server is software (and sometimes the hardware it runs on) that serves web content to clients—typically browsers—over the internet using protocols like HTTP or HTTPS. 

## What Web Servers Do

Web servers handle requests from clients (like your browser) and respond with the appropriate content. When you type a URL into your browser, the browser sends a request to the web server hosting that website, and the server returns the requested files (HTML, CSS, JavaScript, images, etc.).

## Importance of Web Servers

Web servers are crucial because they:

1. **Enable the World Wide Web** - They're the foundation of how websites are delivered to users
2. **Manage traffic** - They handle multiple concurrent requests efficiently
3. **Provide security** - They implement HTTPS, access controls, and other security measures
4. **Optimize performance** - Modern web servers use caching, compression, and other techniques
5. **Enable application hosting** - They serve dynamic content from server-side applications
6. **Route and load balance** - They distribute traffic across multiple servers

## Main Web Servers in Use Today

### 1. Nginx
- Known for high performance and low resource usage
- Excels at serving static content and as a reverse proxy
- Handles concurrent connections extremely well
- Used by ~33% of all websites

### 2. Apache HTTP Server
- The original popular web server with decades of history
- Highly configurable and feature-rich
- Works on almost every operating system
- Powers ~31% of websites

### 3. Microsoft IIS (Internet Information Services)
- Windows-based web server
- Tightly integrated with Microsoft technologies (.NET, etc.)
- Common in enterprise environments
- Serves about 6-8% of websites

### 4. LiteSpeed
- Drop-in replacement for Apache with better performance
- Popular with hosting providers
- About 10% market share and growing

### 5. Caddy
- Modern web server with automatic HTTPS
- Simple configuration and modern features
- Growing in popularity for new projects

### 6. Node.js
- JavaScript runtime that can function as a web server
- Popular for JavaScript applications and APIs

### 7. Tomcat
- Java-based server for Java web applications
- Technically a servlet container rather than a pure web server

Each has different strengths and is suited to different use cases, which is why they coexist in the market. Nginx and Apache remain the most widely deployed, with Nginx continuing to gain popularity due to its performance characteristics.


### 🚦 Role of a Web Server in a Rails App

1. **Receives HTTP Requests**
   When someone visits your Rails website (`https://yourapp.com`), the web server:

   * Accepts the incoming HTTP request (e.g., GET `/posts`),
   * Passes it to the Rails app.

2. **Forwards the Request to the Rails App Server**
   The web server (like **Nginx** or **Apache**) typically sits **in front of** the Rails app server (like **Puma**, **Unicorn**, or **Passenger**).
   It forwards the request to the Rails app using protocols like **Rack**.

3. **Handles Static Assets**
   It serves static files like:

   * HTML, CSS, JS
   * Images
   * Fonts
     *without involving Rails*, saving resources and improving performance.

4. **Load Balancing & Reverse Proxy**
   If you run multiple instances of your app (e.g., in production), the web server can:

   * Distribute requests across multiple Puma processes (load balancing),
   * Act as a reverse proxy to hide internal app architecture.

5. **Security & Optimization**
   It handles:

   * SSL (HTTPS encryption),
   * Request rate-limiting,
   * GZIP compression,
   * Caching headers.

---

### 📦 Typical Setup in Production

```
Internet
   ↓
[Nginx or Apache]  ← Handles SSL, routing, static assets
   ↓
[Puma or Unicorn]  ← Executes your Rails app code
   ↓
[Database, Redis, etc.] ← Backend services
```

---

### 💡 Example:

If a user visits `/posts`, here's what happens:

* Nginx receives the request.
* If it's a static asset, Nginx serves it directly.
* If it’s a dynamic request, Nginx forwards it to Puma.
* Puma runs the Rails code (`PostsController#index`).
* Rails generates HTML or JSON.
* Puma sends the response back to Nginx.
* Nginx sends it back to the user’s browser.

Absolutely! Let’s break down the concept of a **reverse proxy**, and how it works specifically with **Nginx + Rails + Puma** on a Linux server.

---

## 🔁 What is a Reverse Proxy?

A **reverse proxy** is a server that:

* Sits **in front of** one or more **backend servers (like Puma)**,
* Accepts **client requests** (e.g., from browsers),
* And **forwards** them to the **appropriate backend server**,
* Then **returns the response** back to the client.

Think of it like a receptionist:

* You talk to the receptionist (Nginx),
* They decide which person in the office (Puma) should handle your request,
* And they bring the response back to you.

---

## 🧱 Nginx + Puma + Rails: How They Work Together

### 🔧 Scenario: You have a Linux server running:

* **Nginx**: Web server + reverse proxy
* **Puma**: Rails application server
* **Rails app**: Your actual business logic
* **Linux**: Ubuntu or similar OS hosting all of this

### 🧭 Flow:

1. **User sends request**

   ```
   GET https://yourapp.com/posts
   ```

2. **Nginx (Reverse Proxy) handles the request**

   * Handles SSL/TLS if HTTPS
   * Routes request to Puma
   * Optionally serves static assets

3. **Nginx forwards request to Puma**

   * Internally, Nginx sends the request to `http://localhost:3000` (or wherever Puma is listening)
   * Puma is running the Rails app, processes the request

4. **Puma processes the Rails code**

   * For example, calls `PostsController#index`
   * Queries the database, renders HTML or JSON

5. **Puma sends response back to Nginx**

6. **Nginx sends final response to user**

---

## 📂 File Example: Nginx Config for Rails + Puma

Here's a simple config you’d place in `/etc/nginx/sites-available/myapp`:

```nginx
server {
    listen 80;
    server_name yourapp.com;

    root /home/deploy/myapp/public;

    location / {
        proxy_pass http://localhost:3000;  # Puma listens here
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Ssl on;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location ~ ^/assets/ {
        expires max;
        gzip_static on;
    }

    error_page 500 502 503 504 /500.html;
}
```

💡 Don't forget to link the file:

```bash
sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t  # Test config
sudo systemctl reload nginx  # Apply changes
```

---

## 📌 Benefits of Using Nginx as a Reverse Proxy for Rails

| Feature            | Benefit                                  |
| ------------------ | ---------------------------------------- |
| **SSL Handling**   | Nginx manages HTTPS and certificates     |
| **Static Files**   | Nginx serves them faster than Rails      |
| **Load Balancing** | Can balance across multiple Puma workers |
| **Security**       | Hides backend app from direct access     |
| **Compression**    | Can GZIP responses for speed             |

---

Would you like help writing a systemd service to manage Puma too? That way it starts automatically on boot and plays nicely with Linux.
