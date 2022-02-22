One may specify custom configuration types while implementing Paratreet main classes. The following example shows everything necessary for registering a custom configuration type,
```cpp
struct GravityMain : public paratreet::Main<GravityData, GravityConfiguration> {
    ...
};

struct GravityConfiguration: public paratreet::Configuration {
    double gravitationalConstant = 6.67408E-11;
    
    GravityConfiguration(void) {
        // this field can be in the param-file, like: "dGravitationalConstant = 6.67408E-11"
        // or, it can be passed via the command-line, like: -gconst 6.67408E-11
        this->register_field("dGravitationalConstant", "gconst", false, gravitationalConstant);
    }

    GravityConfiguration(CkMigrateMessage* m) : paratreet::Configuration(m) {}

    virtual void pup(PUP::er &p) override {
        paratreet::Configuration::pup(p);
        p | gravitationalConstant;
    }

    PUPable_decl_inside(GravityConfiguration);
};
```

This example allows reading an _optional_, double-typed field from `*.param` files, called `dGravitationalConstant`. It accomplishes this by:
* Registering user-defined fields.
* PUP'ing user-defined fields.
* Referring to `PUPable_decl_inside`.

Accessing members of a custom configuration type can be achieved via:
`paratreet::getConfiguration<GravityConfiguration>().gravitationalConstant`

The `register_field` call works as follows: `register_field(<fieldName>, <command-line argument>, <required>, <field>);`

One can pass a value of `nullptr` for the command-line argument if they do not wish to accept the field via the command-line.

Note, an error will be thrown when the field's value is not specified if `required` is true.

The prefixes of field names indicate their type:
| prefix   | type        |
|----------|-------------|
| b        | bool        |
| d        | double      |
| i \| n   | int         |
| ach \| s | std::string |

We support custom data types for fields through specializations of the `FieldConverter` trait. We defer to `Configuration.h` for examples like:
```cpp
template<>
struct FieldConverter<DecompType> {
    DecompType operator()(const char* val) const {
        ...
    }
};
```

One can query how a user sets a field's value using the `origin_of` method of their configurations. This will return "unknown" when the field's value is not specified via a param-file or the command-line.

One can change which argument is used to load a configuration file by passing a different string to the constructor of `Configuration`, by default it is `-x`.
