This is the list of topics under discussion considered for inclusion in P4-16:


| Topic | References | Owner | Target | PR | Status |
|-------|------------|-------|--------|----|--------| 
| Allow `int<>` and `typedefs` in enum | | | | |
| `optional` match kind | | @stefanheule | | |
| Specify semantics of match kinds | | @jafingerhut, @vladimir | | |
| Side-effects in select labels |  | @mbudiu-vmw |  | [851](https://github.com/p4lang/p4-spec/pull/851) |  |
| Side-effects in action arguments | | @mbudiu-vmw | | [852](https://github.com/p4lang/p4-spec/pull/852) | |
| if statements in parsers | [p4c#2127](https://github.com/p4lang/p4c/issues/2127) | @mbudiu-vmw |  | [808](https://github.com/p4lang/p4-spec/pull/808), [p4c#2386](https://github.com/p4lang/p4c/pull/2386) | |
| Additional function annotations | [detailed discussion](https://github.com/jafingerhut/p4-guide/tree/master/extern-annotations) | @jafingerhut | | [#802](https://github.com/p4lang/p4-spec/issues/802) | | 
| Structure overlays | | @mbudiu-vmw | |  [#656](https://github.com/p4lang/p4-spec/pull/656) | Needs implementation in p4c |
| Tuple field access | [#864](https://github.com/p4lang/p4-spec/issues/864) | @jnfoster | | | |
| enum typeName | [p4c#2391](https://github.com/p4lang/p4c/issues/2391) | @hesingh | | | |
| Ordering of annotations | [#715](https://github.com/p4lang/p4-spec/issues/715) | @jafingerhut | | |
| Ordering of table properties | [#779](https://github.com/p4lang/p4-spec/issues/779) | | | | |
| `setValid(bool)` | [#742](https://github.com/p4lang/p4-spec/issues/742) | @hanw | | | | |
| Naming consistency   |[#762](https://github.com/p4lang/p4-spec/issues/762) | @vgurevich |  ||
| Pragmas | | @vgurevich | | | |
| Default values for type parameters | [p4c#1585](https://github.com/p4lang/p4c/issues/1585) | @hanw | |[p4c#1637](https://github.com/p4lang/p4c/pull/1637) |
| A module system to replace #include | [#628](https://github.com/p4lang/p4-spec/issues/628), [Notes](https://github.com/p4lang/p4-spec/wiki/Modules-Notes), [Questions](https://docs.google.com/document/d/1W1JnecoTCcgPjSObb7ZaCvPTubO5Vmbalain7NROSNo/edit?ts=5e517b94#) | @jnfoster, @jafingerhut, @mbudiu-vmw |  | [#718](https://github.com/p4lang/p4-spec/issues/718) [#798](https://github.com/p4lang/p4-spec/pull/798) |
| Abstract methods in extern objects; these are already an experimental feature, with lots of subtle problems, including capturing the environment | [#561](https://github.com/p4lang/p4-spec/issues/561) [p4c#1175](https://github.com/p4lang/p4c/issues/1175) [p4c#1468](https://github.com/p4lang/p4c/pull/1468) [p4c#1284](https://github.com/p4lang/p4c/pull/1284) | @mbudiu-vmw || [#771](https://github.com/p4lang/p4-spec/pull/771) |
| Type unification of lists and tuples | [#792](https://github.com/p4lang/p4-spec/issues/792) | @mbudiu-vmw | | | Needs implementation in p4c |
| New match kinds | [#794](https://github.com/p4lang/p4-spec/issues/794) [#795](https://github.com/p4lang/p4-spec/issues/795) | @stefanheule | | [p4c#2146](https://github.com/p4lang/p4c/pull/2146) | Needs implementation in bmv2 |
| Semantics of directionless parameters | [p4c#1958](https://github.com/p4lang/p4c/issues/1958) | @mbudiu-vmw | | | Not supported in p4c; needs better error message |
| Documenting/standardizing the IR | | @chrispsommers | | |
| Useful generics using some form of type constraints | | @jnfoster | | |
| Local type definitions | [#687](https://github.com/p4lang/p4-spec/issues/687) | N/A | |
| Operator overloading, may be useful for supporting newly introduced types | [#616](https://github.com/p4lang/p4-spec/issues/616) | N/A | | |
| Supporting both hit and switch | [#485](https://github.com/p4lang/p4-spec/issues/485) | N/A | | |
| Writable “in” arguments | [#424](https://github.com/p4lang/p4-spec/issues/424) | N/A | | |
| Header stack initializers | [#198](https://github.com/p4lang/p4-spec/issues/198) | N/A | | |
| Named field lists | [#51](https://github.com/p4lang/p4-spec/issues/51) | N/A | | |
| Some form of iterators | [#84](https://github.com/p4lang/p4-spec/issues/84) | N/A | | | 
| List expressions as left values | [#752](https://github.com/p4lang/p4-spec/issues/752) | N/A | | |
| Padding fields | [683](https://github.com/p4lang/p4-spec/issues/683) | @jafingerhut | | |
| Padding packets | [587](https://github.com/p4lang/p4-spec/issues/587) | @jafingerhut | | |
| Recirculate in P4-16 + v1model | [p4c#1669](https://github.com/p4lang/p4c/issues/1669), [slides](https://github.com/p4lang/p4c/files/2928911/recirculate.pdf) | @mbudiu-vmw || [p4c#1698](https://github.com/p4lang/p4c/pull/1698)  | Will not fix |
| Update grammar for `>>` | [p4c#2156](https://github.com/p4lang/p4c/issues/2156), [p4c#2161](https://github.com/p4lang/p4c/issues/2161) | @chrisdodd, @mbudiu-vmw | 1.2.1 | [p4c#2166](https://github.com/p4lang/p4c/pull/2166/files), [#809](https://github.com/p4lang/p4-spec/pull/809) | Merged |
| Eliminate annotations on `const entries` | [p4c#2129](https://github.com/p4lang/p4c/pull/2129)  | @jnfoster | 1.2.1 | [#803](https://github.com/p4lang/p4-spec/pull/803) | Merged |
| Empty statements in parsers | [p4c#2127](https://github.com/p4lang/p4c/issues/2127) | @mbudiu-vmw | 1.2.1 | [#804](https://github.com/p4lang/p4-spec/pull/804), [p4c#2131](https://github.com/p4lang/p4c/pull/2131) | Merged |
| Structured annotations | [#789](https://github.com/p4lang/p4-spec/issues/789) | @chrispsommers | 1.2.1 | [#796](https://github.com/p4lang/p4-spec/pull/796) [p4c#2227](https://github.com/p4lang/p4c/pull/2227) | Merged |
| InfInt shifts | [p4c#2206](https://github.com/p4lang/p4c/issues/2206) | @mbudiu-vmw | 1.2.1 | [#814](https://github.com/p4lang/p4-spec/pull/814) | Merged |
| Clarify return/exit behavior | [#822](https://github.com/p4lang/p4-spec/issues/822) | @jafingerhut | 1.2.1 | [#823](https://github.com/p4lang/p4-spec/pull/823) | Merged |
| Structure-valued expressions | Already implemented | @mbudiu-vmw | 1.2.1 | [#773](https://github.com/p4lang/p4-spec/pull/773) [p4c#2255](https://github.com/p4lang/p4c/pull/2255) | Merged|
| `@noWarn` | [p4c#2306](https://github.com/p4lang/p4c/pull/2306) | @chrisdodd, @mbudiu-vmw | 1.2.1 | [#839](https://github.com/p4lang/p4-spec/pull/839) | Merged |
| Out of range index | [805](https://github.com/p4lang/p4-spec/issues/805) | @jafingerhut | 1.2.1 | [#812](https://github.com/p4lang/p4-spec/pull/812) | Merged |
| Pure function annotation | [p4c#2112](https://github.com/p4lang/p4c/pull/2112) [#800](https://github.com/p4lang/p4-spec/issues/800) | @chrissdodd @jafingerhut | 1.2.1 | [#802](https://github.com/p4lang/p4-spec/issues/802), [#835](https://github.com/p4lang/p4-spec/issues/835) [p4c#2121](https://github.com/p4lang/p4c/pull/2121) | Merged | 
| Casts from/to enums | [#793](https://github.com/p4lang/p4-spec/issues/793) | @mbudiu-vmw | 1.2.1 | [#841](https://github.com/p4lang/p4-spec/pull/841) [p4c#2018](https://github.com/p4lang/p4c/pull/2018) | Merged |
| Default initializers | [#773](https://github.com/p4lang/p4-spec/pull/773) | @mbudiu-vmw, @vgurevich | 1.2.1 | [p4c#2224](https://github.com/p4lang/p4c/pull/2224), [#797](https://github.com/p4lang/p4-spec/pull/797) | Merged |
| Clarify initialization of direction out parameters | [846](https://github.com/p4lang/p4-spec/issues/846) | @jafingerhut | 1.2.1 | [848](https://github.com/p4lang/p4-spec/issues/848) | Merged |
| Allow concatenation of signed values | [p4c#2334](https://github.com/p4lang/p4c/issues/2334) | @mbudiu-vmw | 1.2.1 | [853](https://github.com/p4lang/p4-spec/pull/853) | Merged |
| Initial value of local header variables | [845](https://github.com/p4lang/p4-spec/issues/845) | @jafingerhut | 1.2.1 | [850](https://github.com/p4lang/p4-spec/issues/850) | Merged |
| Side-effects in keys | [#830](https://github.com/p4lang/p4-spec/issues/830) | @mbudiu-vmw, @jafingerhut | 1.2.1 |  [834](https://github.com/p4lang/p4-spec/issues/834) | Merged |

# Meeting Minutes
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