This table will be removed soon, we are migrating to maintaining these topics as issues.


| Topic | References | Owner | PR | Status |
|-------|------------|-------|----|--------| 
| Modifying tables in the dataplane | [#889](https://github.com/p4lang/p4-spec/issues/889) | @jafingerhut | | Migrated to issue |
| Generic structures | [#892](https://github.com/p4lang/p4-spec/issues/892) | @mbudiu-vmw | [p4c#2592](https://github.com/p4lang/p4c/pull/2592) | Migrated to issue |
| Ordering of annotations | [#715](https://github.com/p4lang/p4-spec/issues/715) | @jafingerhut, @mbudiu-vmw | | Migrated to issue |
| A quick way to rename actions | [p4c#2501](https://github.com/p4lang/p4c/issues/2501) | @vgurevich | | Migrated to issue; Vladimir will write 2 PRs on the spec |
| A more general `switch` statement | | @jafingerhut | [#887](https://github.com/p4lang/p4-spec/pull/887), [p4c#2575](https://github.com/p4lang/p4c/pull/2575) | Migrated to issue |
| Should last `switch` case require having a body? | | @jafingerhut | [#887](https://github.com/p4lang/p4-spec/pull/887)  | Probably best discussed as part of "A more general `switch` statement" |
| Unions for non-header objects | [discussion](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.google.com%2Fdocument%2Fd%2F1IhC-J-ZZF2mfWcEyXRhlnpNqfAnDHuQ-0RO_dglxTgM%2Fedit%3Fusp%3Dsharing_eil%26invite%3DCLvO0bkF%26ts%3D5f0733f9&data=02%7C01%7Cmbudiu%40vmware.com%7C01f3705cb2334dbcf5c108d837db159b%7Cb39138ca3cee4b4aa4d6cd83d9dd62f0%7C0%7C0%7C637320761386508129&sdata=36gAa7UPi6LDBvr7pCJP%2BasB7uZJPpfPAUukk3xfPTw%3D&reserved=0) [#896](https://github.com/p4lang/p4-spec/issues/896) | @jafingerhut | | Migrated to issue |
| Type-based disambiguation | [#884](https://github.com/p4lang/p4-spec/issues/884) | @vgurevich | | Migrated to issue | 
| Parse varbit values | | @mbudiu-vmw | [#883](https://github.com/p4lang/p4-spec/pull/883) | Migrated to issue |
| Table initializer syntax | [p4c#2456](https://github.com/p4lang/p4c/issues/2456) | | | | 
| Controlling the way parsers are implemented; semantics of parser exceptions | [#880](https://github.com/p4lang/p4-spec/issues/880) | @vgurevich | | Migrated to issue |
| Anonymous structs | | @vgurevich, @jnfoster | | |
| Tuple fields | [864](https://github.com/p4lang/p4-spec/issues/864) | @mbudiu-vmw, @jnfoster | [877](https://github.com/p4lang/p4-spec/pull/877) [p4c#2451](https://github.com/p4lang/p4c/pull/2451) | Migrated to issue |
| Casts to/from int | [p4c#2444](https://github.com/p4lang/p4c/issues/2444) | @mbudiu-vmw | | Migrated to issue |
| `optional` match kind | | @stefanheule | | Migrated to issue |
| Specify semantics of match kinds | | @jafingerhut, @vladimir | | |
| Side-effects in select labels |  | @mbudiu-vmw | [851](https://github.com/p4lang/p4-spec/pull/851) |  |
| Side-effects in action arguments | | @mbudiu-vmw | [852](https://github.com/p4lang/p4-spec/pull/852) | |
| if statements in parsers | [p4c#2127](https://github.com/p4lang/p4c/issues/2127) | @mbudiu-vmw | [808](https://github.com/p4lang/p4-spec/pull/808), [p4c#2386](https://github.com/p4lang/p4c/pull/2386) | Migrated to issue |
| Additional function annotations | [detailed discussion](https://github.com/jafingerhut/p4-guide/tree/master/extern-annotations) | @jafingerhut | [#802](https://github.com/p4lang/p4-spec/issues/802) | Migrated to issue | 
| Structure overlays | | @mbudiu-vmw | [#656](https://github.com/p4lang/p4-spec/pull/656) | Migrated to issue; Needs implementation in p4c |
| Ordering of table properties | [#779](https://github.com/p4lang/p4-spec/issues/779) | | | |
| `setValid(bool)` | [#742](https://github.com/p4lang/p4-spec/issues/742) | @hanw | | | |
| Naming consistency   |[#762](https://github.com/p4lang/p4-spec/issues/762) | @vgurevich | |
| Pragmas | | @vgurevich | | | |
| Default values for type parameters | [p4c#1585](https://github.com/p4lang/p4c/issues/1585) | @hanw |[p4c#1637](https://github.com/p4lang/p4c/pull/1637) |
| A module system to replace #include | [#628](https://github.com/p4lang/p4-spec/issues/628), [Notes](https://github.com/p4lang/p4-spec/wiki/Modules-Notes), [Questions](https://docs.google.com/document/d/1W1JnecoTCcgPjSObb7ZaCvPTubO5Vmbalain7NROSNo/edit?ts=5e517b94#) | @jnfoster, @jafingerhut, @mbudiu-vmw | [#718](https://github.com/p4lang/p4-spec/issues/718) [#798](https://github.com/p4lang/p4-spec/pull/798) | Migrated to issue |
| Abstract methods in extern objects; these are already an experimental feature, with lots of subtle problems, including capturing the environment | [#561](https://github.com/p4lang/p4-spec/issues/561) [p4c#1175](https://github.com/p4lang/p4c/issues/1175) [p4c#1468](https://github.com/p4lang/p4c/pull/1468) [p4c#1284](https://github.com/p4lang/p4c/pull/1284) | @mbudiu-vmw | [#771](https://github.com/p4lang/p4-spec/pull/771) | Migrated to issue |
| Type unification of lists and tuples | [#792](https://github.com/p4lang/p4-spec/issues/792) | @mbudiu-vmw | | Needs implementation in p4c |
| New match kinds | [#794](https://github.com/p4lang/p4-spec/issues/794) [#795](https://github.com/p4lang/p4-spec/issues/795) | @stefanheule | [p4c#2146](https://github.com/p4lang/p4c/pull/2146) | Migrated to issue, Needs implementation in bmv2 |
| Documenting/standardizing the IR | | @chrispsommers | | |
| Useful generics using some form of type constraints | | @jnfoster | | Migrated to issue |
| Local type definitions | [#687](https://github.com/p4lang/p4-spec/issues/687) | N/A | |
| Operator overloading, may be useful for supporting newly introduced types | [#616](https://github.com/p4lang/p4-spec/issues/616) | N/A | | |
| Supporting both hit and switch | [#485](https://github.com/p4lang/p4-spec/issues/485) | N/A | | |
| Writable “in” arguments | [#424](https://github.com/p4lang/p4-spec/issues/424) | N/A | | |
| Header stack initializers | [#198](https://github.com/p4lang/p4-spec/issues/198) | @vgurevich | | Migrated to issue |
| Named field lists | [#51](https://github.com/p4lang/p4-spec/issues/51) | N/A | | |
| Some form of iterators | [#84](https://github.com/p4lang/p4-spec/issues/84) | N/A | | | 
| List expressions as left values | [#752](https://github.com/p4lang/p4-spec/issues/752) | N/A | | |
| Padding fields | [683](https://github.com/p4lang/p4-spec/issues/683) | @jafingerhut | | |
| Padding packets | [587](https://github.com/p4lang/p4-spec/issues/587) | @jafingerhut | | |
| Recirculate in P4-16 + v1model | [p4c#1669](https://github.com/p4lang/p4c/issues/1669), [slides](https://github.com/p4lang/p4c/files/2928911/recirculate.pdf) | @mbudiu-vmw | [p4c#1698](https://github.com/p4lang/p4c/pull/1698)  | Will not fix |

# Meeting Minutes

Starting in July 2020, minutes for LDWG meetings are kept in a Google Doc:
- [https://docs.google.com/document/d/1XSgdXeG1UuF1FM_XAqxDrHeN4dHZWBnJPKVS6SnGNwM/](https://docs.google.com/document/d/1XSgdXeG1UuF1FM_XAqxDrHeN4dHZWBnJPKVS6SnGNwM/)

Minutes for older LDWG meetings can be found here:
- [Oct 23, 2017](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes:-Oct-23,-2017)
- [Nov 27, 2017](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes:-Nov-27,-2017)
- [Jan 22, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-January-22,-2018)
- [Feb 12, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-February-12,-2018)
- [Mar 5, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-March-5,-2018)
- [Mar 26, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-March-26,-2018)
- [Apr 16, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-April-16,-2018)
- [May 7, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-Meeting-minutes:-May-7,-2018)
- [Nov 5, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-November-5,-2018)
- [Dec 3, 2018](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-December-3,-2018)
- [Jan 7, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-January-7,-2019)
- [Feb 4, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-February-4,-2019)
- [March 4, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-March-4,-2019)
- [April 1, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-April-1,-2019)
- [April 8, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-April-8,-2019)
- [April 15, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-April-15,-2019)
- [April 22, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-April-22,-2019)
- [May 6, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-May-6,-2019)
- [June 3, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-June-3,-2019)
- [July 1, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-July-1,-2019)
- [August 4, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-August-4,-2019)
- [September 16, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-September-16,-2019)
- [November 4, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-November-4,-2019)
- [December 16, 2019](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-December-16,-2019)
- [January 6, 2020](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-January-6,-2020)
- [February 3, 2020](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-February-3,-2020)
- [March 2, 2020](https://github.com/p4lang/p4-spec/wiki/LDWG-meeting-minutes,-March-2,-2020)
- [June 20, 2020](https://github.com/p4lang/p4-spec/wiki/LDWG-Brainstorming,-June-22,-2020)
- [August 17, 2020](https://github.com/p4lang/p4-spec/wiki/LDWG-Brainstorming,-August-17,-2020)