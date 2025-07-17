## Overview

The form system uses a shared `formState` object to collect and manage form data from multiple form elements. Each form element updates this shared state when users interact with it, and the submit element sends this data to external endpoints.

## FormState Structure

The `formState` is a plain JavaScript object that serves as the central data store for all form inputs. Each form element stores its value using the element's label as the key.

```typescript
// Example formState structure
{
  "Name": "John Doe",
  "Email": "john@example.com",
  "Message": "Hello world!",
  "Country": "USA"
}
```

## Form Elements and Data Handling example

### TextboxElementComponent

The textbox element handles single-line text input and stores its value in the `formState` object.

```typescript
// From TextboxElementComponent.tsx
<Input
    type='text'
    autoComplete={node.AutoComplete ? 'on' : 'off'}
    placeholder={node.Placeholder ?? ''}
    onChange={(e) => props.formState[node.Label!] = e.target.value }
/>
```

**Key points:**
- Uses the element's `Label` as the key in `formState`
- Updates `formState` on every onChange event
- Supports autocomplete and placeholder features

## Form Submission

### SubmitElementComponent

The submit element handles form submission and sends data to external endpoints.

```typescript
// From SubmitElementComponent.tsx
<Button onClick={(e) => {
    console.log(props.formState)
    axios.post((window as any).submitUrl, props.formState)
    .then(response => {
        alert('Form submitted successfully!');
    })
    .catch(error => {
        console.error('Error submitting form:', error);
    });
}}>
    {node.Label}
</Button>
```

**Key points:**
- Logs the complete `formState` for debugging
- Sends data via HTTP POST to the configured endpoint
- Provides user feedback on success/failure

## Data Flow

1. **Data Collection**: Form elements update `formState` as users interact with them
2. **Data Validation**: Each element can have validators (required, format, etc.)
3. **Data Submission**: Submit button sends the complete `formState` to the configured endpoint
4. **Response Handling**: Success/error feedback is provided to the user

## Integration with External Systems

### Webhook Configuration

The submission endpoint is configured via the `submitUrl` property on the window object:

```typescript
// The submitUrl is accessed from the global window object
axios.post((window as any).submitUrl, props.formState)
```

### Data Format

All form data is sent as a JSON object with the following structure:

```json
{
  "field_label_1": "field_value_1",
  "field_label_2": "field_value_2",
  "field_label_n": "field_value_n"
}
```

### External Storage Options

The system can integrate with various external storage solutions:

- **REST APIs**: Any HTTP endpoint that accepts JSON POST requests
- **Webhooks**: Third-party services that can receive form data
- **Database APIs**: Direct integration with database services
- **Email Services**: Form data can be sent via email notifications

## Error Handling

The current implementation includes basic error handling:

```typescript
.catch(error => {
    console.error('Error submitting form:', error);
});
```
