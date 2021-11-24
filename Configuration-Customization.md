One may specify custom configuration types while implementing Paratreet main classes. The following example shows everything necessary for registering a custom configuration type,

    struct GravityMain : public paratreet::Main<GravityData, GravityConfiguration> {
         ...
    };

    struct GravityConfiguration: public paratreet::Configuration {
         double gravitationalConstant = 6.67408E-11;
         
         GravityConfiguration(void) {
              this->register_field("dGravitationalConstant", false, gravitationalConstant);
         }

         GravityConfiguration(CkMigrateMessage* m) : paratreet::Configuration(m) {}

         virtual void pup(PUP::er &p) override {
              paratreet::Configuration::pup(p);
              p | gravitationalConstant;
         }

         PUPable_decl_inside(GravityConfiguration);
    };

This example allows reading an _optional_, double-typed field from `*.param` files, called `dGravitationalConstant`. It accomplishes this by:
* Registering user-defined fields.
* PUP'ing user-defined fields.
* Referring to `PUPable_decl_inside`.

Accessing members of a custom configuration type can be achieved via:
`paratreet::getConfiguration<GravityConfiguration>().gravitationalConstant`

The `register_field` call works as follows: `register_field(<fieldName>, <required>, <field>);`

Note, an error will be thrown when the field's value is not specified if `required` is true.

The prefixes of field names indicate their type:
| prefix   | type        |
|----------|-------------|
| b        | bool        |
| d        | double      |
| i \| n   | int         |
| ach \| s | std::string |

If one needs fields of a custom data-type, they need to write a value acceptor method. We defer to `Configuration.h` for examples, specifically:
`inline void Field<...>::accept(const Value& value)`
