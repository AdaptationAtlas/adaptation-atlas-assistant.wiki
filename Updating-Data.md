To update data when new datasets are added...

### Backend Deploys

To deploy the backend, you need to rebuild the container and deploy it to ECS. This process is managed via a Github Action workflow.

#### Two Ways to Trigger the Workflow
Merge into main:

- Committing and merging any changes to the backend code, Terraform files, or the workflow itself into the main branch will automatically trigger the deployment workflow.

Manual Trigger:

- You can manually run the "Rebuild Container and Deploy to ECS" workflow without creating a Pull Request.
- Keep in mind only users with write permissions can execute this workflow.
- Navigate to the workflow page listed under Actions.

  <img width="603" height="380" alt="Screenshot 2025-12-10 at 3 25 21 PM" src="https://github.com/user-attachments/assets/a220c38a-c4ad-4680-b8b3-b34389ddc734" />

- Click on the `Rebuild Container and Deploy to ECS` workflow.
- Find and click the "Run workflow" button where a dropdown menu will appear.
- Ensure the `main` branch is selected.
- Click the final "Run workflow" button.

  <img width="900" height="280" alt="Screenshot 2025-12-10 at 3 24 57 PM" src="https://github.com/user-attachments/assets/31ca8756-5f52-48b1-8724-b42effee8cbe" />



