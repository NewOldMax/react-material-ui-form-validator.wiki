Currently it's beta support, you can install it by `npm i react-material-ui-form-validator@next`.

It supports:
- [x] `TextField`
- [ ] `Select` (not tested)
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

<SelectValidator
    name="country"
    validators={['required']}
    errorMessages={['required field']}
    value={data.country}
    onChange={this.onChange}
    formControl={<FormControl />}
    inputLabel={<InputLabel>Country</InputLabel>}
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