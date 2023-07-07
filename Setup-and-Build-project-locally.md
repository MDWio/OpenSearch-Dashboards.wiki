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
6. Replace [URL_TO_PLUGIN_ZIP] with the link to the opensearch-dashboards-plugin in /src/dev/build/tasks/os_packages/docker_generator/templates/Dockerfile.
7. Replace 'OPENSEARCH_HOST', 'OPENSEARCH_USERNAME', 'OPENSEARCH_PASSWORD' in /config/opensearch_dashboards.yml
8. Setup opensearch-dashboards-plugin for local development
   - `cd plugins/`
   - `git clone https://github.com/opensearch-project/security-dashboards-plugin.git`
   - `git checkout 2488aa2a` - switch to 1.3.2 version
9. Setup dashboards-reporting for local development
   - `cd plugins/`
   - `git clone https://github.com/opensearch-project/dashboards-reporting.git`
   - `git checkout 7a850c20` - switch to 1.3.2 version
10. Install dependencies
    - move to root directory `cd ../..` 
    - `yarn osd bootstrap`
11. Run the project (for the first run it compiles bundles, so the Dashboards will be ready in one minute, it happens only for the first start)
    - `yarn start`
### Notes
- to clear all dependencies, use `yarn osd clear`
- to get values for the 5th and 6th steps, ask administrator for them

### Build for Prod
1. Build by the command. It can take around 10 minutes.
   - `yarn run build --docker --release`
2. Move to build docker directory
   - `cd build/opensearch-dashboards-docker`
3. Create zip (it also can be done via GUI)
   - `zip -r opensearch-dashboards-docker-[new_version_number].zip ./`
4. Send created zip to administrator to update Prod

### Troubleshooting
- if you face error while commit, try to use this command `git commit --no-verify -m "commit message"`
- if you face error while building or starting project, verify your python version is 3.8.x