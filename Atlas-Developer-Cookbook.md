# Atlas Developer Cookbook

A comprehensive guide for developers working on the Atlas of Drowned Towns System. This cookbook provides practical instructions, code examples, and best practices for maintaining and enhancing the system.

## Table of Contents

1. [Time Series Data Management](#time-series-data-management)
2. [React Development Guidelines](#react-development-guidelines)
3. [System Architecture Notes](#system-architecture-notes)

## Time Series Data Management

### Overview

Time series data allows the Atlas system to track changes over time for various geographic entities. This feature is essential for understanding the historical evolution of towns, regions, and basins.

### Supported Asset Types

The following asset types can have time series data:

- **Locale** - Geographic regions
- **Locale - Region** - Sub-regional areas
- **Locale - Basin** - River basin areas
- **Towns** - Individual communities

> **Note**: Project assets do not support time series data as they represent point-in-time information.

### Adding Time Series Data

#### Step-by-Step Process

1. **Prepare Data**
   - Create an Excel spreadsheet with the required data
   - Ensure proper column headers and data formatting
   - Save in a supported format (.xlsx, .csv)

2. **Upload to System**
   - Upload the spreadsheet to the Atlas system
   - Recommended location: `timefiles` directory
   - Note the file location for later reference

3. **Attach to Asset**
   - Navigate to the target asset page (locale or town)
   - Use the **Attach** panel to link the uploaded file
   - Set the tag to `localedata`
   - Save the asset

4. **Generate Time Series**
   - Click the **Generate Time Series** button
   - Wait for processing to complete
   - Page will reload automatically on success

5. **Review and Edit**
   - Click on **Time Data** to view generated data
   - Edit values as needed
   - Verify data accuracy

#### Excel Spreadsheet Format

##### Required Structure

All time series spreadsheets must include:
- **Header row**: Column names (must be lowercase)
- **Data rows**: One row per year
- **Year column**: Integer values representing years
- **Data columns**: Varying by asset type

##### Example: Town Data

| year | population | men | women | children | owners | tenants | homevalue | rent | vocation | birthplace |
|------|------------|-----|-------|----------|--------|---------|-----------|------|----------|------------|
| 1952 | 228        | 88  | 99    | 28       | 10     | 110     | 25000.00  | 100.0| lumberjack, storekeeper, housewife, farmer, clerk | OR, WA, CA, ID, TX |

##### Example: Region/Basin Data

| year | population | urban | rural |
|------|------------|-------|-------|
| 1952 | 228        | 125   | 87    |

### Data Schema by Asset Type

#### Region Assets
**Required columns**: `year`, `population`, `urban`, `rural`

#### Basin Assets  
**Required columns**: `year`, `population`, `urban`, `rural`

#### Town Assets
**Required columns**: `year`, `population`, `men`, `women`, `children`, `owners`, `tenants`, `homevalue`, `rent`, `vocation`, `birthplace`

### Column Specifications

| Column Name | Data Type | Description | Example |
|-------------|-----------|-------------|---------|
| year | integer | The year of the data | 1952 |
| population | integer | Total population count | 228 |
| men | integer | Male population count | 88 |
| women | integer | Female population count | 99 |
| children | integer | Number of children | 28 |
| owners | integer | Number of homeowners | 10 |
| tenants | integer | Number of renters | 110 |
| homevalue | float | Average property value in USD | 25000.00 |
| rent | float | Average rental price in USD | 100.0 |
| vocation | string | Top five occupations (comma-separated) | lumberjack, storekeeper, housewife, farmer, clerk |
| birthplace | string | Top five birthplaces (comma-separated) | OR, WA, CA, ID, TX |

### Best Practices

- **Data Quality**: Verify all numeric values are reasonable
- **Consistency**: Use consistent formatting across all spreadsheets
- **Documentation**: Include notes about data sources and methodology
- **Validation**: Test with small datasets before processing large files

## React Development Guidelines

### Dynamic Content Requirements

When working with React components that pull data from WordPress, ensure all content is dynamic and nothing is static.

#### Required Variables

Add these variables to any component that uses fetch operations:

```javascript
export const dynamic = 'force-dynamic';
export const fetchCache = 'only-no-store';
```

#### Implementation Example

```javascript
// Example component with dynamic content
export const dynamic = 'force-dynamic';
export const fetchCache = 'only-no-store';

export default function DynamicComponent() {
  // Component implementation
}
```

### Performance Considerations

- **Caching**: Use appropriate caching strategies for different data types
- **Loading States**: Implement proper loading indicators
- **Error Handling**: Provide user-friendly error messages
- **Optimization**: Minimize unnecessary re-renders

## System Architecture Notes

### Key Components

- **Frontend**: React-based web applications
- **Backend**: WordPress CMS for content management
- **Database**: Structured data storage with metadata
- **File Storage**: S3-based file management system
- **Mapping**: Interactive geographic visualization tools

### Development Environment

- **Version Control**: Git with GitHub
- **Deployment**: Vercel for web applications, Heroku for map services
- **Infrastructure**: AWS services (S3, Lambda, API Gateway)
- **Content Management**: WordPress.com integration

### Testing Guidelines

- **Unit Tests**: Test individual components and functions
- **Integration Tests**: Verify component interactions
- **User Testing**: Validate user experience and accessibility
- **Performance Testing**: Ensure acceptable load times

---

## Getting Help

- **Documentation**: Check related documentation pages
- **Code Reviews**: Submit pull requests for review
- **Team Communication**: Reach out to the development team
- **Issue Tracking**: Use GitHub issues for bug reports and feature requests

---

*This cookbook is a living document. Please contribute improvements and updates as you discover better practices.*