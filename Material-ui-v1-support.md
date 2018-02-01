Currently it's beta support, you can install it by `npm i react-material-ui-form-validator@next`

It supports:
- [x] `TextField`
- [x] `Select`

Autocomplete isn't supported because material-ui v1 doesn't implement it, so you must create AutoComplete validator by yourself.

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

````