This was a session composed of 4 short presentations with ideas about future directions of the P4 language.
A video recording is available at [https://vod.video.cornell.edu/media/P4+Language+Design+Working+Group+-+Brainstorming/1_l8z9d16x](https://vod.video.cornell.edu/media/P4+Language+Design+Working+Group+-+Brainstorming/1_l8z9d16x).

# P4++, by Leonid Ryzhyk, Mihai Budiu, Ben Pfaff (VMware Research)

This is a proposal to combine P4 with a declarative Datalog-based programming language for programming the control-plane.  The combined language would have a unified type system and allow two-way communication between the dataplane and the control-plane using tables.  The central operation of the control-plane is incremental view maintenance.  

[Presentation slides](https://github.com/p4lang/p4-spec/wiki/files/p4plus-2020-08-17.pdf).

# Constraints for P4Runtime APIs: Stefan Heule, Steffen Smolka, Konstantin Weitz (Google)

This proposal uses annotations on table actions to constrain the kinds of actions that can be inserted at runtime.
Currently the annotations are written as strings that contain P4-like expressions.

[Presentation slides](https://github.com/p4lang/p4-constraints/blob/master/docs/2020-08-17_LDWG.pdf)
 
# Extending P4 Parsers: Hemant Singh, Alex Bernstein (MNK Consulting) 

This is a proposal using object-oriented techniques to allow parsers to be extended by "overriding" certain states and data structures.
This would be a pure compile-time transformation (no dynamic dispatch needed). This has been tested in a prototype that does source-to-source translation.

[Presentation slides](https://github.com/p4lang/p4-spec/wiki/files/hemant-2020-08-17.pdf)

# Tagged unions: Andy Fingerhut (Barefoot)

The proposal has two parts:
- generalize switch statements to also operate on scalar values (bit, enum)
- create a new type of safe tagged union which can be manipulated using switch statements.

Notes for this proposal are available in the following [google docs document](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.google.com%2Fdocument%2Fd%2F1IhC-J-ZZF2mfWcEyXRhlnpNqfAnDHuQ-0RO_dglxTgM%2Fedit%3Fusp%3Dsharing_eil%26invite%3DCLvO0bkF%26ts%3D5f0733f9&data=02%7C01%7Cmbudiu%40vmware.com%7C01f3705cb2334dbcf5c108d837db159b%7Cb39138ca3cee4b4aa4d6cd83d9dd62f0%7C0%7C0%7C637320761386508129&sdata=36gAa7UPi6LDBvr7pCJP%2BasB7uZJPpfPAUukk3xfPTw%3D&reserved=0).
