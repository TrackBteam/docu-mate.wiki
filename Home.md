Welcome to the docu-mate wiki!
 # errors and solutions
 ## error
  (Could not find public function for 'documents:createDocument'. Did you forget to run npx convex dev or npx convex deploy?)
 ### description
   it indicates that the createDocument mutation is not yet available on the Convex server. This can happen if you haven't deployed the mutation or started your Convex development server.

 ## solution
   Ensure Convex Dev Server is Running

   Run the following command to start the Convex dev server in your project directory:
   ```bash
  
   npx convex dev
   ```
   This command runs the development server locally and makes your mutations available.