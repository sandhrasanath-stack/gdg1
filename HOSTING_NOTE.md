To deploy the "Wanted Poster" web page, I followed these steps:
1.  **Environment Setup:** Installed Node.js and the Firebase CLI (`firebase-tools`) to allow my computer to communicate with Google Cloud.
2.  **Project Initialization:** Used `firebase login` to authenticate and `firebase init hosting` to link my local folder to my Firebase project. I configured the site to use the current directory as the public root.
3.  **Manual Deployment:** Instead of using an automated GitHub pipeline, I used the `firebase deploy` command. This uploaded my `index.html` file directly to the Firebase servers.
4.  **The Update:** To change the bounty on the poster, I modified the local HTML file and ran `firebase deploy` again. Firebase detected the change and updated the live site instantly.
A **Content Delivery Network (CDN)** is a system of distributed servers that deliver web content to users based on their geographic location.

When I deployed my poster to Firebase Hosting, it didn't just sit on one single computer in one city. Instead, Firebase cached my files across a global network of "Edge Servers." 

**Why this matters:**
* **Speed:** If someone in London opens my link, the CDN serves the page from a London server rather than a server in the US.
* **Reliability:** If one server goes down, the CDN automatically routes the user to the next closest server.
* **Efficiency:** It reduces "latency" (lag), making the "Wanted Poster" load almost instantly anywhere in the world.