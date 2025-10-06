# Atlas Administrator Cookbook

A comprehensive guide for Atlas of Drowned Towns System administrators. This cookbook provides step-by-step instructions for managing the collection, updating content, and maintaining system operations.

## Table of Contents

1. [Getting Started as an Administrator](#getting-started-as-an-administrator)
2. [System Access Requirements](#system-access-requirements)
3. [Web Site Management](#web-site-management)
4. [Collection Management](#collection-management)
5. [Map Management](#map-management)
6. [Configuration and Settings](#configuration-and-settings)
7. [Troubleshooting](#troubleshooting)

## Getting Started as an Administrator

### What is an Atlas Administrator?

Atlas Administrators are trained team members responsible for:
- Managing and updating the Atlas collection data
- Curating historical artifacts and narratives
- Maintaining website content and functionality
- Configuring system parameters and settings
- Deploying updates to the public-facing systems

### Prerequisites

Before becoming an administrator, you should:
- Complete the [[Administrator Training|Administrator-Training]] program
- Have basic computer and internet skills
- Understand the historical context of drowned towns
- Be familiar with content management systems

## System Access Requirements

### Required Accounts

All administrators need accounts on the following platforms:

| Platform | Purpose | Access Level |
|----------|---------|--------------|
| **WordPress.com** | Content management and blog posts | Editor or Administrator |
| **Vercel.com** | Web site deployment management | Team member |
| **Heroku.com** | Map application deployment | Team member |
| **Amazon Web Services** | Database and file management | Limited access |
| **GitHub** | Source code access and updates | Contributor |
| **MEC402** | File upload system access | User account |

### Account Setup

1. **Request Access**: Contact your system administrator for account creation
2. **Two-Factor Authentication**: Enable 2FA on all accounts for security
3. **Password Management**: Use strong, unique passwords for each platform
4. **Access Documentation**: Keep account credentials in a secure location

## Web Site Management

### Overview

The Atlas web site consists of two main components:
- **WordPress-managed content**: Blog posts, narratives, and interpretive materials
- **React-based pages**: Home, About, Directory, and other core pages

### Making Changes to React Pages

#### Prerequisites

To modify React-based pages, you need:
- GitHub account with repository access
- Git installed on your computer
- Basic knowledge of HTML/CSS/JavaScript

#### Setup Process

1. **Clone the Repository**
   ```bash
   git clone [repository-url]
   cd [repository-name]
   ```

2. **Configure Git Authentication**
   - Generate a Personal Access Token on GitHub
   - Configure Git with your credentials
   - Test access with a simple commit

3. **Make Changes**
   - Edit files in your local copy
   - Test changes locally if possible
   - Commit changes with descriptive messages

4. **Deploy Changes**
   ```bash
   git add [changed-files]
   git commit -m "Description of changes"
   git push origin main
   ```

#### Automatic Deployment

Changes pushed to the main branch automatically deploy to Vercel within minutes. Monitor the Vercel dashboard for deployment status.

### WordPress Content Management

#### Editable Content Types

- **Blog Posts**: News, updates, and announcements
- **Interpretations**: Historical narratives and analysis
- **About Page**: Project description and team information
- **Learn More Page**: Educational resources and links
- **Contact Form**: Communication channels
- **Terms and Conditions**: Legal information

#### Content Guidelines

- **Accuracy**: Verify all historical information
- **Citations**: Include proper source attributions
- **Accessibility**: Use clear language and proper formatting
- **Consistency**: Follow established style guidelines

## Collection Management

### Asset Management

#### Uploading Documents

1. **Access the Portal**: Navigate to the Collection Portal
2. **Select Asset Type**: Choose appropriate document type
3. **Upload File**: Select and upload your document
4. **Add Metadata**: Fill in required and optional fields
5. **Save Asset**: Complete the asset creation process

#### Linking Assets

- **Asset to Asset**: Create relationships between related items
- **File to Asset**: Attach uploaded files to existing assets
- **URL References**: Link to external resources when appropriate

#### Document Operations

- **Upload**: Add new documents to the collection
- **Move**: Reorganize documents within the system
- **Archive**: Mark documents as inactive (deletion not currently supported)
- **Update**: Modify existing document metadata

### Adding New Content Types

**Note**: Adding new asset types is a developer task, not an administrator task.

### Tag Management

#### Adding Tags to Individual Assets

1. Navigate to the asset page in the Portal
2. Use the basic interface to add new tags
3. Save changes to apply the new tags

#### Adding Tags to Document Types

1. Access the DocType editor in the Portal
2. Select the target document type
3. Add new tags that will apply to all assets of that type
4. Save changes to apply globally

> **Note**: Tag management for document types requires portal and map code updates.

## Map Management

### Overview

The Atlas Map provides interactive geographic exploration of the collection. Administrators can modify various map features to improve user experience and data presentation.

### Modifiable Features

#### Time Slider Configuration

- **Begin Date**: Set the earliest date for historical data
- **End Date**: Set the latest date for historical data
- **Default Range**: Configure the initial time period shown

#### Geographic Outlines

- **Project Boundaries**: Add, delete, or revise project area outlines
- **Region Boundaries**: Modify regional geographic divisions
- **Basin Boundaries**: Update river basin definitions
- **Place Markers**: Add or modify town and location markers

> **Important**: Project outlines should eventually be replaced with official US Army Corps of Engineers shapefiles for accuracy.

#### Information Panel Updates

- **Content**: Update text and descriptions
- **Links**: Modify related resource connections
- **Media**: Add or change images and documents

### Map Overlay Management

#### Current Overlay Types

- **Historical Maps**: Period-appropriate cartographic materials
- **Aerial Photography**: Historical and contemporary aerial views
- **Satellite Imagery**: Current geographic context
- **Custom Overlays**: Specialized thematic maps

#### Overlay Creation Guidelines

- **File Formats**: Use supported raster formats (avoid tilesets)
- **Geographic Bounds**: Ensure proper coordinate systems
- **Quality Standards**: Maintain appropriate resolution and clarity
- **Metadata**: Include source information and date ranges

> **Technical Note**: As of July 30th, 2024, tilesets have bounds handling issues. Use raster files instead.

### Overlay Behavior

- **Locale Filtering**: Overlays appear/disappear based on selected geographic areas
- **Boundary Checking**: Raster files automatically hide when outside visible map bounds
- **Performance**: Optimize file sizes for smooth user experience

## Configuration and Settings

### Global Settings

#### Zoom Speed Configuration

Administrators can adjust the map zoom speed for better user experience:

1. **Access Settings**: Navigate to the Portal Sheets page
2. **Find Global Settings**: Search for document type 'settings'
3. **Edit Configuration**: Click on the 'global' record
4. **Adjust Zoom Speed**: Modify the `zoomspeed` tag value
5. **Save Changes**: Apply the new configuration

#### Recommended Values

- **60**: Good default setting (balanced speed)
- **1**: Fastest zoom (may be disorienting)
- **760**: Very slow zoom (precise control)

### Caption Management

#### Caption Display Rules

- **Short Captions** (< 320 characters): Display below images
- **Long Captions** (> 320 characters): Display to the right of images
- **Optimal Length**: 125 words or less for readability

#### Character Guidelines

- **320 characters**: Approximately 53-64 words
- **Best Practice**: Keep captions concise and informative
- **Formatting**: Use proper punctuation and grammar

## Troubleshooting

### Common Issues

#### Deployment Problems

1. **Check Vercel Status**: Log into Vercel.com
2. **Review Deployment Logs**: Look for error messages
3. **Verify Code Changes**: Ensure all changes are properly committed
4. **Contact Development Team**: Report persistent issues

#### Content Display Issues

1. **Clear Browser Cache**: Refresh with hard reload
2. **Check WordPress Settings**: Verify content is published
3. **Review Portal Configuration**: Ensure proper asset linking
4. **Test in Different Browser**: Avoid WordPress login conflicts

### Testing Best Practices

#### WordPress Testing

- **Separate Browsers**: Edit in one browser, test in another
- **Incognito Mode**: Test without login interference
- **Multiple Devices**: Verify mobile and desktop compatibility
- **User Perspective**: Test as a non-logged-in visitor

#### Content Validation

- **Preview Mode**: Use preview features before publishing
- **Cross-Reference**: Verify information across multiple sources
- **User Feedback**: Gather input from team members
- **Regular Review**: Schedule periodic content audits

## Getting Help

### Support Resources

- **Documentation**: Review relevant manual sections
- **Team Communication**: Contact other administrators for assistance
- **Developer Support**: Escalate technical issues to development team
- **Training Materials**: Refer to [[Administrator Training|Administrator-Training]] for refreshers

### Reporting Issues

When reporting problems, include:
- **Description**: Clear explanation of the issue
- **Steps to Reproduce**: Detailed reproduction steps
- **Expected vs. Actual**: What should happen vs. what does happen
- **Environment**: Browser, device, and account information
- **Screenshots**: Visual evidence when helpful

---

## Quick Reference

### Common Commands

```bash
# Git operations for web site updates
git add [files]
git commit -m "Description"
git push origin main
```

### Important URLs

- **Main Website**: https://www.drownedtowns.com
- **Interactive Map**: https://map.drownedtowns.com/map2
- **Collection Portal**: http://dev-atlas-portal.s3-website-us-west-2.amazonaws.com/pages/home
- **WordPress Admin**: https://wordpress.com

### Contact Information

- **Technical Issues**: Development team
- **Content Questions**: Project director
- **Training**: Administrator training coordinator

---

*This cookbook is maintained by the Atlas development team. Please report errors or suggest improvements.*


