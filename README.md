# Simple Web App for Git Branching and Deployment Demo

This is a minimal web application you can use to demonstrate:
- Creating a new branch
- Making code changes
- Committing and merging
- Deploying updates

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/your-repo.git
   cd your-repo
   ```

2. **Create a new branch**
   ```bash
   git checkout -b feature/update-message
   ```

3. **Make changes**
   - Edit `index.html` (for example, change the welcome message).

4. **Commit your changes**
   ```bash
   git add index.html
   git commit -m "Update welcome message"
   ```

5. **Merge changes to main branch**
   ```bash
   git checkout main
   git merge feature/update-message
   ```

6. **Deploy**
   - For GitHub Pages:
     - Push your changes:
       ```bash
       git push origin main
       ```
     - Go to repository settings -> Pages, and set the branch to `main` and root folder.

## Customizing

Feel free to add new features or modify the content for your demo.

---

Happy coding!# myownproject
