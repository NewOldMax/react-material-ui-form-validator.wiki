If you want to validate inputs with ``onBlur`` event, you can do this following way (if you want to use ``required`` validation rule with ``onBlur`` you should add ``true`` as second parameter to ``validate`` function):

````javascript
import React from 'react';
import RaisedButton from 'material-ui/RaisedButton';
import { TextValidator, ValidatorForm  } from 'react-material-ui-form-validator';

export default class SomeComponent extends React.Component {
    state = {
       data: { email: '' },
    }

    handleValue = (event) => {
        const { data } = this.state.data;
        data[event.target.name] = event.target.value;
        this.setState({ data });
    }

    handleBlur = (event) => {
        // set true as second parameter to onBlur required validation
        this.[event.target.name].validate(event.target.value);
    }

    handleSubmit = () => {
        // your submit logic
    }

    render() {
        const { data } = this.state;
        return (
            <ValidatorForm
                ref={r => (this.form = r)}
                onSubmit={this.handleSubmit}
                instantValidate={false}
            >
                <TextValidator
                    ref=(r => (this.email = r))
                    name="email"
                    value={data.email}
                    onBlur={this.handleBlur}
                    onChange={this.handleValue}
                    validators={['isEmail', 'required']}
                    errorMessages={['wrong email', 'this field is required']}
                />
                <RaisedButton onClick={() => this.form.submit()} />
            </ValidatorForm>
        );
    }
}
````