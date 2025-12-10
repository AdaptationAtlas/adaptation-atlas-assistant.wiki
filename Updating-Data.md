To update data when new datasets are added...

### Backend Deploys

To deploy the backend, you need to rebuild the container and deploy it to ECS. This process is managed via a Github Action workflow.

#### Two Ways to Trigger the Workflow
Merge into main:

- Committing and merging any changes to the backend code, Terraform files, or the workflow itself into the main branch will automatically trigger the deployment workflow.

Manual Trigger:

- You can manually run the "Rebuild Container and Deploy to ECS" workflow without creating a Pull Request.
- Navigate to the workflow page.
- Find and click the "Run workflow" button.
- A dropdown menu will appear.
- Ensure the `main` branch is selected.
- Click the final "Run workflow" button.

