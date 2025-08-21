## Description
Your own Joomla extension directory
Historically, the component has developed as a catalog of extensions for the Joomla CMS. With its help, Joomla extension developers can create their own equivalent of the Joomla Extensions Directory. However, the possibilities of using the component are not limited to this.

## Catalog of digital projects
The component ensures the creation and operation of a catalog of digital projects (programs, files, scripts, extensions, modules, etc.), allows you to manage their descriptions, characteristics, and provides the ability to download. 

![Catalog of digital projects. Component for Joomla](https://github.com/user-attachments/assets/c0a7af55-6fba-4516-aa3e-a94cb576cd7c)

## Paid download
Thanks to the key manager, you can arrange a paid download on your website.To do this, it is enough to select "Download type: Paid" in the project and then you can download the file only if the license key is specified.

![key manager](https://github.com/user-attachments/assets/8132f72b-f57c-4f02-a9f6-0f06c8418515)

## Versioning
The component provides versioning of digital projects, with the ability to specify stability (Development, Alpha, Beta, Release Candidate, Stable) and manage the description of changes. 

![component provides versioning of digital projects](https://github.com/user-attachments/assets/ba77b710-0a9a-4f88-b13c-5a289e27c71d)

## Statistical functionality
The component includes statistical functionality with the ability to track the number of downloads for each specific version.

## File Storage
The directory structure allows you to store files outside the root directory, which provides a high degree of protection and eliminates downloading via a direct link to the file, bypassing the component.

## For Joomla! developers
Developers who create extensions for CMS Joomla! are provided with additional functionality to create and operate their own update server as part of the component.

## Changelog URL
In Joomla 4, in the admin panel before updating, it is possible to view the changes made in the new version of the extension. You can also see them in the extension manager's list in System - Management - Extensions when you click on the extension version. However, this is only possible if in [The XML manifest of the extension contains the changelog URL](https://docs.joomla.org/Adding_changelog_to_your_manifest_file), which contains a specially generated XML file describing the changes. This feature has been added to SW JProjects. 

![Joomla Changelog URL](https://github.com/user-attachments/assets/83f93c86-0758-48e8-a62a-6d1d663e817d)


- the file is generated automatically
- data for describing changes is filled in based on the data specified when creating versions of the SW JProjects project
- The Changelog URL settings option has been added to the component settings. This parameter specifies the default language for displaying information - about the extension in the admin panel of a third-party site. For example, you have a multilingual website and you fill out the version information in 2 languages. This parameter determines which language your users will see the information in.
- the changelog link is automatically added to the XML of the update server. You need to add the link to the XML manifest manually.
- the codes for inserting the update server and the changelog URL can be seen on the project's edit page, in the Joomla tab.
- added a Changelog view button in XML format to the toolbar with buttons on the project editing page

## Features
- Convenient multilingualism
- The system of protection against duplicate pages
- OpenGraph and X (Twitter) meta
- Caching the Joomla Extension Update server manifest!

## Additional extensions
- Version Module Included in the package
- Project Module Included in the package
- Content plugin Included in the package
- Smart search plugin for Projects Included in the package
- Smart Search plugin for Documentation Included in the package
- User action log plugin Included in the package
