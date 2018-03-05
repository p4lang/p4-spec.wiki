# Named parameters

The goal of this proposal is to extend the syntax of P4_16 to support named parameters to controls,
tables, actions, externs, and packages. The main motivation is to enable optional parameters to
enable reducing the overhead of listing all parameters and limit the ordering constraints.

## Status quo

The p4c compiler currently supports optional parameters as an experimental feature. This is enabled
by the `@optional` annotation followed by an ordered list of arguments. That is, if an optional
argument is present, all preceeding arguments (non-optional and optional) must be present. Optional
arguments apply to extern methods.

## Design

We propose the following changes:

- Calls specify parameters by name. By default, all parameters must be specified.
- Optional parameters are specified by assigning a default parameter value:
`param_modifier param_type name = default_parameter_value`
- We allow specifying `_` as the default value and the compiler will initialize the optional
  parameter with an appropriate value.
- Mandatory parameters must preceed all optional parameters and all parameters must be called in
  the order in which they were declared. This is similar to C++, except that preceeding optional
  parameters can be fully omitted (as in Python).
- We only allow optional parameters for some kinds of functions:
   - Constructors, including extern constructors and package constructors, controls, tables, and parsers
   - Extern methods
   - Actions
- Optional parameters must be either `in` or directionless

If accepted, the current `@optional` experimental feature will be deprecated in favor of this
proposal.

## Examples

### Controls
Current declarations of IngressParser in PSA:

```
parser IngressParser<H, M, RESUBM, RECIRCM>(
    packet_in buffer,
    out H parsed_hdr,
    inout M user_meta,
    in psa_ingress_parser_input_metadata_t istd,
    in RESUBM resubmit_meta,
    in RECIRCM recirculate_meta);
```

Implementation of IngressParser in psa-example-counters.p4, when the parser does not handle
resubmit or recirculate:

```

parser IngressParserImpl(
    packet_in buffer,
    out headers parsed_hdr,
    inout metadata user_meta,
    in psa_ingress_parser_input_metadata_t istd,
    in empty_metadata_t resubmit_meta,
    in empty_metadata_t recirculate_meta)
```


Implementation of IngressParser in psa-example-resubmit.p4, when the parser only implements
resubmit:

```
parser IngressParserImpl(
    packet_in buffer,
    out headers parsed_hdr,
    inout metadata user_meta,
    in psa_ingress_parser_input_metadata_t istd,
    in resubmit_metadata_t resub_meta,
    in empty_metadata_t recirculate_meta) { ... }
```

With proposed named parameters, the declaration makes the `resubmit_meta` and `recirculate_meta`
named parameters, with default values.

Declaration:
```
parser IngressParser<H, M, RESUBM, RECIRCM>(
    packet_in buffer,
    out H parsed_hdr,
    inout M user_meta,
    in psa_ingress_parser_input_metadata_t istd,
    in RESUBM resubmit_meta = _,
    in RECIRCM recirculate_meta = _);
```

The counter example implementation declaration becomes:
```
parser IngressParserImpl(
    packet_in buffer,
    out headers parsed_hdr,
    inout metadata user_meta,
    in psa_ingress_parser_input_metadata_t istd) { ... }
```

The resubmit example implementation declaration becomes:
```
parser IngressParserImpl(
    packet_in buffer,
    out headers parsed_hdr,
    inout metadata user_meta,
    in psa_ingress_parser_input_metadata_t istd)
    in resubmit_metadata_t resubmit_meta) { ... }
```

### Externs

The `psa_recirculate` extern in PSA is declared as:
```
extern bool psa_recirculate(in psa_egress_output_metadata_t istd,
                            in psa_egress_deparser_input_metadata_t edstd);
```

If we want to recirculate a packet only egress deparser input, we still have to call the method with:

```
psa_recirculate(empty_meta, my_edstd);
```

With named parameters, the definition and the call become:

```
extern bool psa_recirculate(in psa_egress_output_metadata_t istd = _,
                            in psa_egress_deparser_input_metadata_t edstd = _);

// call: no need to pass extra empty_metadata
psa_recirculate(edstd = my_edstd);

```


### Package definitions

The PSA package definition is:
```
package PSA_Switch<IH, IM, EH, EM, NM, CI2EM, CE2EM, RESUBM, RECIRCM> (
    IngressPipeline<IH, IM, NM, CI2EM, RESUBM, RECIRCM> ingress,
    PacketReplicationEngine pre,
    EgressPipeline<EH, EM, NM, CI2EM, CE2EM, RECIRCM> egress,
    BufferingQueueingEngine bqe);
```

If we want a PSA-compatible program without an egress pipeline, we still have to declare all the
Egress related controls (as empty) and instantiate an egress pipeline. With named arguments, the
declaration can be:

```
package PSA_Switch<IH, IM, EH, EM, NM, CI2EM, CE2EM, RESUBM, RECIRCM> (
    IngressPipeline<IH, IM, NM, CI2EM, RESUBM, RECIRCM> ingress = _,
    PacketReplicationEngine pre = _,
    EgressPipeline<EH, EM, NM, CI2EM, CE2EM, RECIRCM> egress = _,
    BufferingQueueingEngine bqe = _);
```

And thus one can instantiate any combination of the pipeline without the need of instantiating all the controls:

```
PSA_Switch(ingress = my_ingress) main;
```

Moreover, since the `pre` and `bqe` are instantiated by default by the architecture, we can remove the need of macro hacks, and declare the switch:

```
PSA_Switch(ingress = my_ingress, egress = my_egress) main;
```


