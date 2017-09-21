If you want to validate inputs with ``onBlur`` event, you can do this following way (if you want to use ``required`` validation rule with ``onBlur`` you should add ``true`` as second parameter to ``validate`` function):

````javascript
import React from 'react';
import RaisedButton from 'material-ui/RaisedButton';
import { ValidatorForm } from 'react-form-validator-core';
import { TextValidator } from 'react-material-ui-form-validator';

export default class SomeComponent extends React.Component {

    constructor() {
        super();
        this.state = { data: {} };
        this.handleValue = this.handleValue.bind(this);
        this.handleBlur = this.handleBlur.bind(this);
        this.handleSubmit = this.handleSubmit.bind(this);
    }

    handleValue(event) {
        const { data } = this.state.data;
        data[event.target.name] = event.target.value;
        this.setState({ data });
    }

    handleBlur(event) {
        // set true as second parameter to onBlur required validation
        this.refs[event.target.name].validate(event.target.value);
    }

    handleSubmit() {
        // your submit logic
    }

    render() {
        const { data } = this.state;
        return (
            <ValidatorForm
                onSubmit={this.handleSubmit}
                instantValidate={false}
            >
                <TextValidator
                    ref="email"
                    name="email"
                    value={data.email}
                    onBlur={this.handleBlur}
                    onChange={this.handleValue}
                    validators={['isEmail', 'required']}
                    errorMessages={['wrong email', 'this field is required']}
                />
                <RaisedButton onClick={() => this.refs.form.submit()} />
            </ValidatorForm>
        );
    }
}
````