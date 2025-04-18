##### Table of Contents
-----
> 1. [Overview](#overview)
> 2. [Prerequisites](#prerequisites)
> 3. [Key directories and files](#key-directories-and-files)
> 4. [Installation](#installation)
> 5. [Testing](#testing)
> 6. [Frontend development](#frontend-development)
> 7. [Further resources](#further-resources)
> 8. [Developer Local Testing Instructions](#developer-local-testing-instructions)

-----
## Overview
The Droplet Template is a Rails 8 application designed to serve as a starting point for creating third-party integrations (called "droplets") for the Fluid software platform platform. This template provides the basic structure and features for creating and managing a Droplet.

## Prerequisites

- Ruby 3.4+ (recommended: 3.4.2)
- Rails 8.0+ (recommended: 8.0.2)
- PostgreSQL 17+
- Node.js 23.8+
- Yarn 4.7+
- Redis 7.0+
- Git

## Key directories and files

- **`app/clients/`** - Client libraries for communicating with the main platform
  - `fluid_client.rb` - Main client for the platform
  - `fluid/droplets.rb` - Module included in the Fluid client that handles the droplet resource

- **`app/frontend/`** - Frontend assets using React and TypeScript
  - `components/` - Reusable React components
  - `entrypoints/` - Entry points for each page
  - `lib/` - Utility functions and helpers
  - `fontawesome.js` - Font Awesome configuration

- **`app/permissions/`** - Role-based permission system
  - `ability.rb` - CanCanCan ability definitions
  - `admin_permissions.rb` - Admin-specific permissions
  - `permission_set.rb` - Base class for permission sets

- **Configuration Files**
  - `tailwind.config.js` - Tailwind CSS configuration
  - `vite.config.js` - Vite bundler configuration
  - `docker-compose.yml` - Docker Compose configuration

## Installation
1. Clone the repository
```bash
git clone git@github.com:fluid-commerce/droplet-template.git
cd droplet-template
```
2. Install the dependencies
```bash
bundle install
yarn install
```
3. Set up the database
```bash
bin/rails db:prepare
```
4. Start the development server using the included development scripts
```bash
bin/dev
```
This will start both the Rails server and the Vite development server for frontend assets.

## Testing
The template includes a comprehensive test suite using Minitest for Ruby code and Jest for JavaScript/TypeScript components.

**Run the Ruby tests with:**
```bash
rails test
```
The test suite includes:

Model tests in `test/models/`<br>
Controller tests in `test/controllers/`<br>
Client tests in `test/clients/`<br>
Permission tests in `test/permissions/`<br>

**Run the JavaScript tests with:***
```bash
yarn test
```
JavaScript tests are adjacent to the files they are testing. Frontend tests are configured with Jest as specified in `jest.config.json`.

## Frontend development

The template uses modern frontend tools for a responsive and interactive UI:

**Tailwind CSS**<br>
Tailwind CSS 4.0 is configured and ready to use for styling. The configuration can be found in `tailwind.config.js`.

**React with TypeScript**<br>
React components are written in TypeScript for type safety and better developer experience. The template includes:

TypeScript configuration in `tsconfig.json` and `tsconfig.node.json`<br>
React components in `app/frontend/components/`<br>
React entrypoints in `app/frontend/entrypoints/`<br>

**Vite for Asset Bundling**<br>
Vite is used for fast frontend development and efficient bundling:

Configuration in `vite.config.js`<br>
Integration with Rails via the `vite-rails` gem

**Font Awesome**<br>
Font Awesome 6.7.2 is included for icons, configured in `app/frontend/fontawesome.js`.

## Further resources

[Rails 8 Documentation](https://guides.rubyonrails.org/)<br>
[Tailwind CSS Documentation](https://tailwindcss.com/docs)<br>
[TypeScript Documentation](https://www.typescriptlang.org/docs/)<br>
[React Documentation](https://react.dev/reference/react)<br>
[Vite Documentation](https://vitejs.dev/guide/)

## Developer Local Testing Instructions
Guide: Setting Up Droplets in Local Testing Environments for Developers
I'll create a comprehensive step-by-step guide for getting droplets up and running in your local testing environment.
Setting Up Fluid Core Repository

Clone the fluid core repository to your local machine
Install all dependencies and set up the database
Start the local server (typically at fluid.lvh.me:3000)

Understanding the Droplets Marketplace
The Droplets Marketplace is accessible via the "droplets marketplace" navigation tab. This page:

Is rendered through fluid-admin React pages (appears as an iframe in the core fluid repo)
Shows which droplets are connected and which are available to install
Allows you to install/connect droplets (creates a company_droplet database entry linking the integration partner and fluid)

Setting Up the Droplets Template Repository

Clone the droplets-template repository
Follow the setup instructions in the repository
Start the local server for the droplets template

Configuring Your Custom Droplet
Once running, configure your droplet through the settings page:

Details Page Section:

Fill in information that will be displayed on the details page in the marketplace


Droplet Fluid API:

The UUID will auto-populate after creation
Add an API key (retrieve from fluid repo's Rails console using company.token)
Set the base_url (where integrator events are sent to fluid, typically fluid.lvh.me:3000 for local testing)


Host Server Section:

Set the base_url where your service is hosted (for events from fluid to the integrator)


Marketplace Page Section:

Set the title that will appear on the droplets marketplace index page



Making Your Droplet Public
After creating your droplet, you'll need to make it public to appear in the marketplace:

Open the Rails console in the fluid repository
Find your droplet record
Update it to set public: true
Save the record

Testing Your Droplet

Refresh the droplets marketplace
Verify your droplet appears in the list of available droplets
Test installation and connection functionality
Verify events are being properly sent between fluid and your droplet