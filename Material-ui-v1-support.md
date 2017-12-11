Currently it's beta support, you can install it by `npm i react-material-ui-form-validator@next`

It supports:
- [x] `TextField`
- [x] `Select` (waiting for standalone component)
- [ ] `Autocomplete` (not tested)

````javascript
<TextValidator
    name="email"
    label="Email"
    validators={['required', 'isEmail']}
    errorMessages={['required field', 'invalid email']}
    value={data.email}
    onChange={this.onChange}
/>

const CustomControl = () => <FormControl someProps />;
const CustomLabel = () => <InputLabel>Country</InputLabel>;

<SelectValidator
    name="country"
    label="Country select"
    validators={['required']}
    errorMessages={['required field']}
    value={data.country}
    onChange={this.onChange}
    SelectProps={{
        MenuProps: {
            className: classes.menu,
        },
    }}
>
    {options}
</SelectValidator>

<AutoCompleteValidator
    name="customer"
    label="Email"
    validators={['required']}
    errorMessages={['required field']}
    value={data.customer}
    onChange={this.onChange}
    autosuggestProps={...autosuggestProps} // <--- check the material-ui v1 autocomplete example
/>

````