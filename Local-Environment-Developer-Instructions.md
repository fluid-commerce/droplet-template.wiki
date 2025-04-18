## Local Environment Developer Instructions
Guide: Setting Up Droplets in Local Environments for Developers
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