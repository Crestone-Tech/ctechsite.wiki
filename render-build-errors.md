## Site works locally but Render Deployment Fails
### Steps leading to the Problem
1. test changes locally; they work
2. commit changes
3. merge PR
4. changes do not show up in the Render version
5. check Render and find that the deployment failed
![image](https://github.com/user-attachments/assets/b2416d0c-ef47-4d0a-a8b7-be2e8beeb067)

6. click ![image](https://github.com/user-attachments/assets/d24aa36a-eece-48d6-99a7-2a202c007fbc) link in Render
7. note error `'React' is declared but its value is never read` as in the following screenshot

![image](https://github.com/user-attachments/assets/70f9f080-a7ec-4cf0-a743-86501a549f2f)
### The Problem/Why it works locally but not in Render
Locally, we typically run in development mode, with Vite serving up the site. TypeScript may show errors if you look in the code, but they won't block Vite from serving up the site.

Render runs in production mode, which means that it first builds the code, into the ./dist directory, and serves the site from there
The build process will stop if it encounters TypeScript errors.

## Solution
- fix the errors thrown by TypeScript, in this case, having imports that aren't used
- commit/merge/wait for Render deployment