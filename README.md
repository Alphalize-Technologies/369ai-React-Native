# 369ai-latest

# Custom Component Documentation

## TextInput Component

The TextInput component is a customizable text input field with various features such as label, icon, password visibility toggle, error message display, and more.

## Usage

Import the TextInput component in your React Native file:

```javascript
import { TextInput } from '@components/common/TextInput';
```

Use the TextInput component in your JSX code:

```javascript
<TextInput
    label="Username"
    iconName="user"
    error="Invalid username"
    onPress={() => console.log('Pressed')}
    password={true}
    dropIcon="arrow-down"
    validate={true}
    onFocus={() => console.log('Focused')}
    // Add other props as needed
/>
```

## Props

| Prop       | Description                                            | Default Value |
|------------|--------------------------------------------------------|---------------|
| label      | The label for the text input.                          | None          |
| iconName   | The name of the icon to display beside the input.      | None          |
| error      | The error message to display.                          | None          |
| onPress    | Function to handle press events.                       | () => {}      |
| password   | Boolean indicating whether the input is a password field. | false       |
| dropIcon   | The name of the icon to display beside the input for dropdown. | None    |
| login      | Boolean indicating whether the input is for login purposes. | false       |
| column     | Boolean indicating whether the input should be displayed in a column layout. | false |
| validate   | Boolean indicating whether the input should be validated. | false       |
| onFocus    | Function to handle focus events.                       | () => {}      |
| ...props   | Additional props to pass to the underlying TextInput component. | None     |

## Examples

### Basic TextInput

```javascript
<TextInput
    label="Username"
    iconName="user"
    placeholder="Enter your username"
    onChangeText={(text) => setUsername(text)}
/>
```

### Password TextInput

```javascript
<TextInput
    label="Password"
    iconName="lock"
    placeholder="Enter your password"
    onChangeText={(text) => setPassword(text)}
    password={true}
/>
```

### TextInput with Error

```javascript
<TextInput
    label="Email"
    iconName="email"
    placeholder="Enter your email"
    onChangeText={(text) => setEmail(text)}
    error={emailError}
/>
```
# DropdownSheet Component

The DropdownSheet component is a reusable dropdown menu implemented using React Native's BottomSheetModal and BottomSheetFlatList components. It provides functionality for selecting items from a list, displaying a modal for creating new items, and refreshing the dropdown list after item creation.

## Installation

To use the DropdownSheet component in your React Native project, you need to ensure that you have installed the required dependencies. You can install them via npm or yarn:

```bash
yarn add @gorhom/bottom-sheet
```

## Usage

Import the DropdownSheet component in your React Native file:

```javascript
import { DropdownSheet } from '@components/common/BottomSheets';
```

Use the DropdownSheet component in your JSX code:

```javascript
<DropdownSheet
    visible={true}
    plusIcon={require('@assets/images/plus.png')}
    refreshDropdown={handleRefreshDropdown}
    items={dropdownItems}
    onValueChange={handleValueChange}
    countryId={selectedCountryId}
    title="Select Country"
    image={true}
/>
```

## Props

| Prop            | Description                                                              | Default Value |
|-----------------|--------------------------------------------------------------------------|---------------|
| visible         | Boolean indicating whether the dropdown sheet should be visible.         | false         |
| plusIcon        | Image source for the plus icon displayed in the header.                  | None          |
| refreshDropdown | Function to refresh the dropdown list after item creation.                | None          |
| items           | Array of items to display in the dropdown list.                          | []            |
| onValueChange   | Function to handle the selection of an item from the dropdown list.       | None          |
| countryId       | ID of the selected country, used for location creation.                   | None          |
| title           | Title displayed in the header of the dropdown sheet.                      | None          |
| image           | Boolean indicating whether to display an image beside each dropdown item.| false         |

## Examples

```javascript
<DropdownSheet
    visible={true}
    plusIcon={require('@assets/images/plus.png')}
    refreshDropdown={handleRefreshDropdown}
    items={dropdownItems}
    onValueChange={handleValueChange}
    countryId={selectedCountryId}
    title="Select Country"
    image={true}
/>
```
Sure, here's the README.md file content for the provided CheckBox component:

# CheckBox Component

The CheckBox component is a simple checkbox input field implemented using React Native's Checkbox component from `react-native-paper`. It allows users to select or deselect options with a label associated with the checkbox.

## Installation

To use the CheckBox component in your React Native project, you need to ensure that you have installed the required dependencies. You can install them via npm or yarn:

```bash
yarn add react-native-paper
```

## Usage

Import the CheckBox component in your React Native file:

```javascript
import { CheckBox } from '@components/common/CheckBox';
```

Use the CheckBox component in your JSX code:

```javascript
<CheckBox
    label="Remember me"
    checked={isChecked}
    onPress={handleCheckBoxPress}
/>
```

## Props

| Prop       | Description                                            | Default Value |
|------------|--------------------------------------------------------|---------------|
| label      | The label for the checkbox.                            | None          |
| checked    | Boolean indicating whether the checkbox is checked.    | false         |
| onPress    | Function to handle press events on the checkbox.       | () => {}      |

## Examples

```javascript
<CheckBox
    label="Remember me"
    checked={isChecked}
    onPress={handleCheckBoxPress}
/>
```

# StringUtils

The StringUtils module provides utility functions for string manipulation.

## Functions

### truncateString

Truncates a string if it exceeds a specified maximum length.

#### Parameters

- `str`: The string to truncate.
- `maxLength`: The maximum length of the string before truncation.

#### Returns

- Returns the truncated string with ellipsis (...) if it exceeds the maximum length; otherwise, returns the original string.

## Usage

Import the `truncateString` function in your project:

```javascript
import { truncateString } from '@utils/common';
```

Use the `truncateString` function in your code:

```javascript
const longString = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
const truncated = truncateString(longString, 20); // Output: "Lorem ipsum dolor s..."
```

## Examples

```javascript
import { truncateString } from './StringUtils';

const longString = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
const maxLength = 20;

const truncated = truncateString(longString, maxLength);
console.log(truncated); // Output: "Lorem ipsum dolor s..."
```

# Button Component

The Button component provides a customizable button for use in React Native applications.

## Usage

Import the Button component in your React Native file:

```javascript
import { Button } from '@components/common/Button';
```

Use the Button component in your JSX code:

```javascript
<Button
  title="Press me"
  onPress={() => console.log('Button pressed')}
/>
```

## Props

| Prop             | Description                                 | Default Value |
|------------------|---------------------------------------------|---------------|
| title            | The text displayed on the button.           | None          |
| onPress          | Function to handle press events on the button. | () => {}    |
| backgroundColor  | Background color of the button.             | #3f51b5       |
| ...props         | Additional props to customize the button style. | None       |

## Examples

```javascript
import { Button } from '@components/common/Button';

<Button
  title="Press me"
  onPress={() => console.log('Button pressed')}
/>
```

# formatDate Function

The formatDate function is a utility function that formats a given date using the `date-fns` library.

## Installation

To use the formatDate function in your project, you need to ensure that you have installed the `date-fns` library. You can install it via npm or yarn:

```bash
yarn add date-fns
```

## Usage

Import the formatDate function in your project:

```javascript
import { formatDate } from '@utils/common/date';
```

Use the formatDate function to format a date:

```javascript
const formattedDate = formatDate(new Date()); // Output: "05 April 2024"
```

You can also specify a custom format string:

```javascript
const formattedDate = formatDate(new Date(), 'dd/MM/yyyy'); // Output: "05/04/2024"
```

## Parameters

- `date`: The date object to format. Defaults to the current date if not provided.
- `formatString`: The format string to specify the output format. Defaults to `'dd MMMM yyyy'`.

## Examples

```javascript
import formatDate from './formatDate';

const formattedDate = formatDate(new Date());
console.log(formattedDate); // Output: "05 April 2024"

const customFormattedDate = formatDate(new Date(), 'dd/MM/yyyy');
console.log(customFormattedDate); // Output: "05/04/2024"
```

# DatePicker Component

The DatePicker component is a simple date picker implemented using the `react-native-modal-datetime-picker` library.

## Installation

To use the DatePicker component in your React Native project, you need to ensure that you have installed the `react-native-modal-datetime-picker` library. You can install it via npm or yarn:

```bash
yarn add react-native-modal-datetime-picker
```

## Usage

Import the DatePicker component in your React Native file:

```javascript
import { DatePicker } from '@components/common/DatePicker';
```

Use the DatePicker component in your JSX code:

```javascript
<DatePicker
    visible={isDatePickerVisible}
    onSelect={handleDateSelect}
    onCancel={hideDatePicker}
/>
```

## Props

| Prop       | Description                                            | Default Value |
|------------|--------------------------------------------------------|---------------|
| visible    | Boolean indicating whether the date picker is visible. | false         |
| onSelect   | Function to handle the selection of a date.            | None          |
| onCancel   | Function to handle cancelation of the date selection.  | None          |

## Examples

```javascript
import React, { useState } from "react";
import { DatePicker } from '@components/common/DatePicker';

const MyComponent = () => {
    const [isDatePickerVisible, setDatePickerVisible] = useState(false);

    const showDatePicker = () => {
        setDatePickerVisible(true);
    };

    const hideDatePicker = () => {
        setDatePickerVisible(false);
    };

    const handleDateSelect = (date) => {
        console.log("Selected date:", date);
        hideDatePicker();
    };

    return (
        <>
            <Button title="Show Date Picker" onPress={showDatePicker} />
            <DatePicker
                visible={isDatePickerVisible}
                onSelect={handleDateSelect}
                onCancel={hideDatePicker}
            />
        </>
    );
};
```
