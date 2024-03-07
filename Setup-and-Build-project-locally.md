### Prerequisite
1. Install Python 3.10.*

### Setup Project
1. Clone the project
   * `git clone https://github.com/MDWio/OpenSearch-Dashboards.git`
2. Move to the project's directory
   * `cd OpenSearch-Dashboards`
3. Switch to dev branch (current version 1.3.2)
   * `git checkout dev`
4. Switch to supported node version
   * `nvm use`
5. Install yarn if it is not already done
   * `npm i -g yarn`
6. Replace 'OPENSEARCH_HOST', 'OPENSEARCH_USERNAME', 'OPENSEARCH_PASSWORD' in /config/opensearch_dashboards.yml
7. Setup opensearch-dashboards-plugin for local development
   - `cd plugins/`
   - `git clone https://github.com/opensearch-project/security-dashboards-plugin.git`
   - `cd security-dashboard-plugin`
   - `git checkout 2488aa2a` - switch to 1.3.2 version
8. Setup dashboards-reporting for local development
   - `cd ../` - go back to plugins folder
   - `git clone https://github.com/opensearch-project/dashboards-reporting.git`
   - `cd dashboards-reporting`
   - `git checkout 7a850c20` - switch to 1.3.2 version
9. Install dependencies
    - `cd ../..` - move to root directory 
    - `yarn osd bootstrap`
10. Run the project (for the first run it compiles bundles, so the Dashboards will be ready in one minute, it happens only for the first start)
    - `yarn start`

### Build for Prod
1. Replace [_URL_TO_SECURITY_PLUGIN_ZIP_], [_URL_TO_REPORTING_PLUGIN_ZIP_] with the links to opensearch dashboards plugins in /src/dev/build/tasks/os_packages/docker_generator/templates/Dockerfile.
2. Build by the command. It can take around 10 minutes.
   - `yarn run build --docker --release`
3. Move to build docker directory
   - `cd build/opensearch-dashboards-docker`
4. Create zip (it also can be done via GUI)
   - `zip -r [dev]-opensearch-dashboards-docker-[new_version_number].zip ./`
5. Send created zip to administrator to update dev/prod

### Notes
- to clear all dependencies, use `yarn osd clear`
- to get values for the 6th step in Setup and 1st step in Build, ask administrator for them

### Troubleshooting
- if you face error while committing, try to use this command `git commit --no-verify -m "commit message"`
- if you face error while building or starting project, verify your python version is 3.8.x