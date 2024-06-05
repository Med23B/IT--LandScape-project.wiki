# Continuous Integration/Continuous Deployment
## DevOPS
DevOps is a set of practices, principles, and cultural philosophies that aims to bridge the gap between software development (Dev) and IT operations (Ops). The main goal of DevOps is to enable organizations to deliver software applications and services at high velocity: evolving and improving products at a faster pace than organizations using traditional software development and infrastructure management processes. 
## The Relationship between DevOps & CI/CD 
* CI/CD is a fundamental practice within the DevOps framework. It directly supports the principles of automation, continuous improvement, and collaboration.
   * **Continuous Integration (CI)** ensures that code changes are automatically tested and integrated into the main codebase frequently. This practice reduces integration issues and allows teams to detect problems early.
   * **Continuous Deployment (CD)** extends CI by automating the deployment of code changes to production or staging environments. This enables faster and more reliable releases.
## Importance of CI/CD

CI/CD is essential for modern software development because it:
- Reduces integration issues
- Ensures higher quality code
- Facilitates faster delivery
- Enhances collaboration between development and operations teams

## Setting Up CI/CD
#### Prerequisites

- **Version Control Systems**: Use Git or another version control system to manage your source code.
- **Basic DevOps Knowledge**: Familiarize yourself with DevOps practices and principles.
#### Choosing the Right Tools
- **CI Tools**: Jenkins, GitHub Actions, GitLab CI/CD, CircleCI, Travis CI.
- **CD Tools**: Spinnaker, ArgoCD, Harness.

#### Installing and Configuring CI/CD Tools
for this project i'll be using [GitHub Actions](https://docs.github.com/en/actions/learn-github-actions)

**GitHub Actions**:
1. Create a Repository/.or use your existing repository.
2. Clone the Repository or connect to it if you already have your one.
3. **Create a Workflow File:** There are two ways to do it.

 *  **Using CLI** 
     * Create the Workflow Directory: in your vs open a new terminal and Navigate to your repository and create a directory for GitHub Actions 
          workflows if it doesn’t already exist using this command `mkdir -p .github/workflows` 
    *  Create a Workflow File:  Create a file in .github/workflows, in my case is  called `Create and publish a Docker image`
  using this command `touch .github/workflows/Create and publish a Docker image`

*  **Using Github website:**

    * open github website and navigate to your repository where you want to set up GitHub Actions.
    * Go to the Actions Tab: Click on the Actions tab at the top of the repository page, click on new workflow github will suggest some workflow templates you can chose one of them but in this documentation i will make my own workflow click on `Set up a workflow yourself`.
    * when click on `Set up a workflow yourself` it will take you directly to an editor with a default `main.yml` file in the
    `.github/workflows `directory, you can rename the file as you like just dont let empty space between words.


![github](https://github.com/Med23B/IT--LandScape-project/assets/160884344/d2191066-c018-4799-9437-5655b3d86982)

![githubaction](https://github.com/Med23B/IT--LandScape-project/assets/160884344/3aff76a2-40ff-4cea-8282-3d7b1f238749)

![workflows](https://github.com/Med23B/IT--LandScape-project/assets/160884344/65c16ffb-f841-4c27-998f-245376051297)

![workflowfile](https://github.com/Med23B/IT--LandScape-project/assets/160884344/138d922b-6ae0-4790-b388-f7b726f9de74)


   *  Define Your Workflow the file bellow is an example of a workfloe file provided by [GitHub Docs ](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images#publishing-images-to-github-packages) its the same file i used for this demo 


````#
name: Create and publish a Docker image

# Configures this workflow to run every time a change is pushed to the branch called `release`.
on:
  push:
    branches: ['release']

# Defines two custom environment variables for the workflow. These are used for the Container registry domain, and a name for the Docker image that this workflow builds.
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

# There is a single job in this workflow. It's configured to run on the latest available version of Ubuntu.
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Sets the permissions granted to the `GITHUB_TOKEN` for the actions in this job.
    permissions:
      contents: read
      packages: write
      attestations: write
      id-token: write
      # 
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      # Uses the `docker/login-action` action to log in to the Container registry registry using the account and password that will publish the packages. Once published, the packages are scoped to the account defined here.
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # This step uses [docker/metadata-action](https://github.com/docker/metadata-action#about) to extract tags and labels that will be applied to the specified image. The `id` "meta" allows the output of this step to be referenced in a subsequent step. The `images` value provides the base name for the tags and labels.
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # This step uses the `docker/build-push-action` action to build the image, based on your repository's `Dockerfile`. If the build succeeds, it pushes the image to GitHub Packages.
      # It uses the `context` parameter to define the build's context as the set of files located in the specified path. For more information, see "[Usage](https://github.com/docker/build-push-action#usage)" in the README of the `docker/build-push-action` repository.
      # It uses the `tags` and `labels` parameters to tag and label the image with the output from the "meta" step.
      - name: Build and push Docker image
        id: push
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      
      # This step generates an artifact attestation for the image, which is an unforgeable statement about where and how it was built. It increases supply chain security for people who consume the image. For more information, see "[AUTOTITLE](/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds)." 
      - name: Generate artifact attestation
        uses: actions/attest-build-provenance@v1
        with:
          subject-name: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME}}
          subject-digest: ${{ steps.push.outputs.digest }}
          push-to-registry: true
      
`````
 The above workflow is triggered by a push to the release branch. It starts by checking out the GitHub repository and using the login action to authenticate with the container registry. then it extracts labels and tags for the Docker image. Finally, it builds the Docker image using the build-push action and publishes it to the container registry.

4. Add Secrets for Secure Data
5. Commit Your Workflow
* Once you've defined your workflow, click commit changes.
* Add a commit message and choose to commit directly to the main branch or create a new branch in this documentation i made a  new branch and name it `release` because its mentioned in the yaml file you can name it what ever you want just dont forget the change the name in the yaml file.
* Click `Commit changes` if you want to commit to the main  or `Propose changes` if you choose to make a new branch.