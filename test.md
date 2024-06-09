
### 1. Home

**Home**

Welcome to the React-Pro-Table Wiki! This documentation will guide you through the installation, usage, and customization of the React-Pro-Table component. Use the sidebar to navigate to different sections of the documentation.

---

### 2. Getting Started
[testing routing system](test2)
**Getting Started**

#### Installation

To install React-Pro-Table, use npm or yarn:

```bash
npm install react-pro-table
# or
yarn add react-pro-table
```

#### Basic Usage

Here's a basic example of how to use React-Pro-Table in your React project:

```jsx
import React from 'react';
import ReactProTable from 'react-pro-table';

const dataList = [
  { name: 'John Doe', age: 28, dateOfBirth: '1993-05-12' },
  { name: 'Jane Smith', age: 34, dateOfBirth: '1987-11-08' },
  // Add more data here
];

const headers = [
  { title: 'Name', accessor: 'name', sortable: true },
  { title: 'Age', accessor: 'age', sortable: true },
  { title: 'Date of Birth', accessor: 'dateOfBirth', sortable: true },
];

const App = () => (
  <ReactProTable
    dataList={dataList}
    headers={headers}
    striped
    bordered
    hoverable
    selectable
    exportOptions={['json', 'csv']}
    filterOptions={[
      { filterBy: 'name', filterType: 'text' },
      { filterBy: 'age', filterType: 'number' },
      { filterBy: 'dateOfBirth', filterType: 'date' },
    ]}
    paginationOptions={{
      itemsPerPageList: [10, 25, 50],
      defaultItemsPerPage: 10,
      showResultsCounts: true,
      showPagination: true,
      showFirstAndLastPageButtons: true,
    }}
    responsive
    onSortClick={(dir, orderBy) => console.log(`Sorting ${dir} by ${orderBy}`)}
    onRowHover={(rowId, rowItems) => console.log(`Hovered row ${rowId}`, rowItems)}
    onRowSelect={(rowId, rowItems) => console.log(`Selected row ${rowId}`, rowItems)}
    onRowExporting={(exportFormat, rowItems) => console.log(`Exporting in ${exportFormat}`, rowItems)}
    onFiltering={(type, value) => console.log(`Filtering ${type} by ${value}`)}
  />
);

export default App;
```

---

### 3. Props and Event Handlers

**Props and Event Handlers**

#### Table Props

| Prop Name        | Description                                                         | Type    |
|------------------|---------------------------------------------------------------------|---------|
| dataList         | Array of objects representing the table data.                       | Array   |
| headers          | Array of objects defining column headers.                           | Array   |
| striped          | (Optional) Boolean to enable striped rows.                          | Boolean |
| bordered         | (Optional) Boolean to enable bordered rows.                         | Boolean |
| hoverable        | (Optional) Boolean to enable row hover effect.                      | Boolean |
| selectable       | (Optional) Boolean to enable row selection.                         | Boolean |
| selectAll        | (Optional) Boolean to enable selecting all rows.                    | Boolean |
| exportOptions    | (Optional) Array of string options for export formats (e.g., 'json', 'csv'). | Array   |
| filterOptions    | (Optional) Array of objects defining filter options for columns.    | Array   |
| paginationOptions| (Optional) Object defining pagination settings.                     | Object  |
| responsive       | (Optional) Boolean to enable table responsiveness.                  | Boolean |

#### Event Handlers

| Event            | Description                                           | Type     |
|------------------|-------------------------------------------------------|----------|
| onSortClick      | Handle sort click event.                              | Function |
| onRowHover       | Handle row hover event.                               | Function |
| onRowSelect      | Handle row select event.                              | Function |
| onRowExporting   | Handle row exporting event.                           | Function |
| onFiltering      | Handle table filtering event.                         | Function |

---

### 4. Customization

**Customization**

React-Pro-Table offers various customization options to tailor the appearance and behavior of the table to your needs.

#### Styling

You can customize the table using CSS classes. Here are some default classes you can override:

```css
.table__top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

/* Table Wrapper */
.table__wrpper { }

.table__wrpper.table__responsive {
  width: 100vw;
  overflow-x: auto;
}

.table__table {
  display: table;
  width: 100%;
  border: 1px solid #ddd;
}

.table__row {
  display: table-row;
  border-bottom: 1px solid #ddd;
}

/* Table Header */
.table__header {
  font-weight: bold;
}

/* Table border section */
.table__row.bordered {
  position: relative;
}

.table__row.bordered::after {
  content: "";
  position: absolute;
  width: 100%;
  border-bottom: 1px solid #ddd;
  top: 100%;
  left: 0;
}

.table__column {
  display: table-cell;
  padding: 8px;
}
```

#### Custom Renderers

You can use custom render functions for your columns:

```jsx
const headers = [
  {
    title: 'Name',
    accessor: row => <strong>{row.name}</strong>,
    sortable: true,
  },
  {
    title: 'Age',
    accessor: 'age',
    sortable: true,
  },
  {
    title: 'Date of Birth',
    accessor: 'dateOfBirth',
    sortable: true,
  },
];
```

---

### 5. Advanced Usage

**Advanced Usage**

#### Filtering

React-Pro-Table supports various types of filters based on the data type.

- **Text Filters**: Contains, Equals, Starts With, Ends With
- **Number Filters**: Equals, Greater Than, Less Than, Between
- **Date Filters**: Equals, Before, After, Between
- **Boolean Filters**: Is True, Is False

#### Example

```jsx
const filterOptions = [
  { filterBy: 'name', filterType: 'text' },
  { filterBy: 'age', filterType: 'number' },
  { filterBy: 'dateOfBirth', filterType: 'date' },
];

const App = () => (
  <ReactProTable
    // Other props
    filterOptions={filterOptions}
    onFiltering={(type, value) => console.log(`Filtering ${type} by ${value}`)}
  />
);
```

---

### 6. Exporting Data

**Exporting Data**

React-Pro-Table allows exporting table data in different formats. Currently supported formats are JSON and CSV.

#### Usage

```jsx
const exportOptions = ['json', 'csv'];

const App = () => (
  <ReactProTable
    // Other props
    exportOptions={exportOptions}
    onRowExporting={(exportFormat, rowItems) => console.log(`Exporting in ${exportFormat}`, rowItems)}
  />
);
```

---

### 7. Pagination

**Pagination**

React-Pro-Table provides customizable pagination options to manage large datasets effectively.

#### Pagination Options

| Option                        | Description                                             | Type    |
|-------------------------------|---------------------------------------------------------|---------|
| itemsPerPageList              | List of items per page options                          | Array   |
| defaultItemsPerPage           | Default number of items per page                        | Number  |
| defaultCurrentPage            | Default current page                                    | Number  |
| showResultsCounts             | Show the total number of results                        | Boolean |
| paginationLabel               | Label for pagination                                    | String  |
| skipToFirstPage               | Enable button to skip to the first page                 | Boolean |
| skipToLastPage                | Enable button to skip to the last page                  | Boolean |
| showPagination                | Show pagination controls                                | Boolean |
| showFirstAndLastPageButtons   | Show buttons to navigate to the first and last pages    | Boolean |

#### Example

```jsx
const paginationOptions = {
  itemsPerPageList: [10, 25, 50],
  defaultItemsPerPage: 10,
  showResultsCounts: true,
  showPagination: true,
  showFirstAndLastPageButtons: true,
};

const App = () => (
  <ReactProTable
    // Other props
    paginationOptions={paginationOptions}
  />
);
```

---

### 8. Contributing

**Contributing**

We welcome contributions to React-Pro-Table! Please follow these steps to contribute:

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Make your changes and commit them with descriptive messages.
4. Push your changes to your fork.
5. Create a pull request to the main repository.

Please make sure to read our [Contributing Guidelines](CONTRIBUTING.md) before submitting your pull request.

---

### 9. License

**License**

React-Pro-Table is licensed under the MIT License. See the [LICENSE](/) file for more details.

---

### 10. FAQ

**FAQ**

**Q: How do

 I customize the table styles?**

A: You can customize the table styles by overriding the default CSS classes or by providing your own CSS.

**Q: Can I use custom render functions for columns?**

A: Yes, you can use custom render functions by specifying a function in the column's `accessor` property.

**Q: How do I handle events such as sorting and filtering?**

A: You can handle events by passing event handler functions as props (e.g., `onSortClick`, `onFiltering`).

---

Feel free to expand on these sections and add more pages as necessary to cover all aspects of your React-Pro-Table component. This structure should provide a comprehensive guide for users to understand, use, and contribute to your project.