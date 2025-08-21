How to fill in project data for Joomla extensions in the SW Projects component, paid download options, settings for Joomla extensions.

## What is a project in SW JProjects?
A project is any downloadable digital product to which versioning is applicable (but not necessarily), and it is also possible to download it for free or for a fee using a license key.Anything can become such a digital product, but the component has historically developed as the basis for a software catalog, including extensions for the Joomla CMS, so it is possible for the project to create versions of it, as well as maintain documentation. Most likely, it is better to use other solutions to download photos, audio or video files.

## Creating a project
To create a project, go to the menu in the `admin panel - Components - SW JProjects - Projects`. Click `create`.
<img width="1906" height="1079" alt="image" src="https://github.com/user-attachments/assets/558d2d21-a4a6-4208-95b1-713c672cb2e3" />

## SW JProjects Project Settings
<img width="1904" height="1039" alt="image" src="https://github.com/user-attachments/assets/a536b187-a5bd-4ee8-b9b3-c5aecd3c513a" />
**Title** The title of the project is visible to users of the site. The name of your digital product.
**Element** - The element is the system name of the project in the SW JProejcts component, a kind of alias analog in Joomla. It must be unique for each project. 
**Alias** - is a regular alias in Joomla, which is used to build the SEF URL of a web page.
**Content, Payment, Joomla, etc.** - Component settings tabs.
**Id** - After saving, the Project Id will be visible here.
**Category** - The main category in which the project will be located. The alias of this category can be in the SEF URL of the project.
**Additional categories** - You can assign an unlimited number of additional categories to a project by creating thematic collections from projects or combining them according to any other logic. For example, your project is a Joomla plugin and is in the main category "plugins". And an additional category can be "For Joomla 5" or "CRM", etc.
**Published** - Project status: published, unpublished, in the trash. An unpublished project is not visible to site users, does not get into the XML sitemap, and the update server and Changelog URLs are disabled for it..Any access to the project will cause error 404.
**Project visibility** - This parameter allows you to set the visibility of the project for the frontend. Creating a private project. Similar to the status of the publication. It is necessary in cases where you want to use the update server and the Xangelog URL for the project, but you do not want users to be able to download this extension on their own. For example, this is a companion extension that is installed as a dependency for the main one, but has its own update server.
**Layout** - You can create your own HTML layouts for project pages and specify your own individual settings for each project. The project-specific settings override the general settings.
### Tab "Content"
The "Content" tab contains a brief and complete description of the digital product. HTML cannot be used in the short description, and Joomla content plugins do not process this field either.

There is a full description in the editor field, you can use content plugins in it. If the documentation for a digital product is small, then it makes sense to put it all on one page in the full description of the project. 

### Tab "Payment"
This tab indicates a paid digital product or a free one. 
<img width="1906" height="1079" alt="image" src="https://github.com/user-attachments/assets/1dfba7c9-c8a5-4c42-8816-f4f99fba5656" />
**Download type** - Possible values: paid, free. If the product is paid, then you can download it only using a valid license key. The key is created for the client in the Keys section.
**Purchase link** - Specify an absolute or relative link where you can make a payment for your digital product. This can be either a link to an online store on your own site, or a link to third-party services. The link will be shown instead of the "download" button. The link will be shown only if the "paid download type" is selected.
**Price** - Specify the cost of your digital product. You can also specify the currency here. This value is displayed the same for all languages of the site if you have a multilingual site.

### Joomla tab
#### Update Server settings for Joomla extensions
If your project is an extension for Joomla, use this section. If not, leave it blank. 
<img width="1344" height="767" alt="image" src="https://github.com/user-attachments/assets/dd3768eb-fc29-497c-bdf9-22a357e69688" />
Here you can choose the type of your Joomla extension:

* component
* file
* language
* library
* package
* plugin
* template

<img width="876" height="351" alt="image" src="https://github.com/user-attachments/assets/a597bfdc-7339-4f87-8648-4f71f5b0a736" />

Additional necessary parameters will be available for some types of Joomla extensions. So for modules, templates, you need to specify the system area - the Website or the Control Panel. And for plugins, you need to specify the directory: `system`, `content`, `editors-xtd`, `console`, etc. This information is displayed on the project page.

Joomla has a system for receiving extension updates from their developers. To do this, the developer must generate an XML file of the update server on his website according to [official Joomla documentation](https://docs.joomla.org/Deploying_an_Update_Server). 

With the SW JProjects component, this is done in a few clicks. Specify the extension type and enable the update server. As soon as at least one version is created for the project, the update server will begin to generate an XML file of the desired structure.

Copy the code from the field to the XML manifest of your extension. When installing it on client sites, Joomla will add your server to the list of update servers and periodically poll it for new versions.

<img width="1223" height="700" alt="image" src="https://github.com/user-attachments/assets/2b135fc6-68dc-4e34-b404-984ad54468c1" />

Then you will be able to update extension versions on your clients' websites in a natural way for Joomla.
<img width="1343" height="767" alt="image" src="https://github.com/user-attachments/assets/7099b526-0f19-408d-8e66-a5b403117e2f" />

Go to the left menu `System - Update - Extensions`.
<img width="1359" height="771" alt="image" src="https://github.com/user-attachments/assets/c5712d36-f98c-480b-8db0-e848d839c7f2" />

#### Changelog URL
Starting with Joomla 4, CMS has the ability to view the list of changes in the extension **before updating**. To do this, the developer must implement on his server for each extension an XML file with descriptions of changes for each extension according to the official Joomla documentation: [Adding changelog to your manifest file](https://docs.joomla.org/Adding_changelog_to_your_manifest_file). 

The SW JProjects component creates a URL for each Joomla Changelog extension automatically. In the previous screenshot, pay attention to the **Changes** button in the list of extension updates. Clicking on it opens a modal window with a list of changes in the new version. This way you can inform your client about new features and potential backward compatibility issues **before** updates the extension. 

The same window with information about changes in the release opens in the list of Joomla extensions. Go to the left menu `System - Extensions - Manage`. Find the desired extension in the list.
<img width="1359" height="768" alt="image" src="https://github.com/user-attachments/assets/85cd1a0a-2887-4c5b-b4f5-a4733991c324" />

If there is a Changelog URL for it (it was added to the XML manifest of the extension), then the version number will be the link that opens the information window.

<img width="1359" height="767" alt="image" src="https://github.com/user-attachments/assets/8b62da58-7399-4834-a1f8-28cbd2dc6924" />

### Tab "URLs"
In this tab, you can specify all external links for the project:

* link to the page showing how the extension works
* terms of support for the extension
* link to the GitHub repository. You can specify any link, not necessarily GitHub, but in this case, redefine the layout in the template or your template to specify your name for the button.
* link to the extension page in JED - the official Joomla extensions marketplace - [Joomla Extensions Directory](https://extensions.joomla.org/)
* Support is a link to the donation page
* documentation - a link to the documentation, if the built-in documentation of SW Projects is not used

<img width="1342" height="767" alt="image" src="https://github.com/user-attachments/assets/b4154e0d-7304-4612-b12c-436d57ecc29b" />

### Tab "Relations"
In this tab for a project, you can specify a link to an external project or an internal one. This may be a link to the library that your Joomla extension depends on, a link to a framework, a service, and so on. For example, you can specify here a link to a third-party developer's GitHub repository or a site where you can download/buy an extension, component, etc. If the project is "internal" - located in your SW JProjects, then select it from the drop-down list.
<img width="1586" height="899" alt="image" src="https://github.com/user-attachments/assets/0055eeb1-7726-4100-b352-660c0074a631" />

### Tab "Images"
<img width="1586" height="899" alt="image" src="https://github.com/user-attachments/assets/71a81764-53de-4c51-ace4-79c6d49e8b94" />
Here you can specify images for the project.

**Icon** - A small image displayed in the list of projects and on the project page.
**Cover** - In the default template, this image is used only for Open Graph tags, the image meta tag. However, you can also use it in your design in your template.
**Gallery** - All screenshots necessary for the project are uploaded here: interface, installation screens, work result, etc.
Specifying images in the project.

<img width="1582" height="899" alt="Specifying images in the project" src="https://github.com/user-attachments/assets/87d3959c-8c9e-4833-8a1e-5ab10f65f6be" />
Specifying images in the project

<img width="1599" height="899" alt="Screenshot of the SW JProjects project on the Cassiopeia Joomla 5 template" src="https://github.com/user-attachments/assets/25af1f95-2839-4188-83bd-928d02e5c959" />
Screenshot of the SW JProjects project on the Cassiopeia Joomla 5 template

### Tab "Metadata"
This tab contains the parameters necessary for SEO (search engine optimization) of your project.

**Header** - This is the `<title>` tag of the page. If the field is not filled in, the <title> tag of the project page contains the project name. But you can make the title more informative, for example: "Download the plugin PLUGIN NAME for Joomla 5 for free." 
**Description** - This is the `meta-description` tag of the project page. There should be a brief description of the project for search engines. Data from the `meta-description` is involved in creating a snippet of the search results.
**Keywords** - This is the `meta-keywords` tag. Some search engines still take this tag into account, although, for example, Google announced that it did not use this tag back in 2009.
**Indexing** - The parameter controls page indexing by adding the noindex and nofollow tags to the page body. 
**Image** - Image for the image meta tag.

<img width="1583" height="899" alt="image" src="https://github.com/user-attachments/assets/b26ddd18-c993-4d0d-a038-e25e235217d5" />
