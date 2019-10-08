This is the list of topics under discussion considered for inclusion in P4-16:


| Topic | References | Owner | Target | PR |
|-------|------------|-------|--------|----|
| Naming consistency   |[#762](https://github.com/p4lang/p4-spec/issues/762) | @vgurevich | 1.3.0 ||
| Default initializers | [#773](https://github.com/p4lang/p4-spec/pull/773) | @mbudiu-vmw, @vgurevich | 1.3.0 ||
| Semantics of directionless parameters | [p4c#1958](https://github.com/p4lang/p4c/issues/1958) | @mbudiu-vmw | | |
| Structure-valued expressions | Already implemented | @mbudiu-vmw | 1.3.0 | [#773](https://github.com/p4lang/p4-spec/pull/773) | 
| Recirculate in P4-16 + v1model | [p4c#1669](https://github.com/p4lang/p4c/issues/1669), [slides](https://github.com/p4lang/p4c/files/2928911/recirculate.pdf) | @mbudiu-vmw || [p4c#1698](https://github.com/p4lang/p4c/pull/1698)  |
| Structure overlays | | @mbudiu-vmw | 1.3.0 |  [#656](https://github.com/p4lang/p4-spec/pull/656) |
| Default values for type parameters | [p4c#1585](https://github.com/p4lang/p4c/issues/1585) | @hanw | |[p4c#1637](https://github.com/p4lang/p4c/pull/1637) |
| A module system to replace #include | [#628](https://github.com/p4lang/p4-spec/issues/628), [Notes](https://github.com/p4lang/p4-spec/wiki/Modules-Notes) | @jnfoster, @jafingerhut, @mbudiu-vmw |  | [#718](https://github.com/p4lang/p4-spec/issues/718) |
| Abstract methods in extern objects; these are already an experimental feature, with lots of subtle problems, including capturing the environment | [#561](https://github.com/p4lang/p4-spec/issues/561) [p4c#1175](https://github.com/p4lang/p4c/issues/1175) [p4c#1468](https://github.com/p4lang/p4c/pull/1468) [p4c#1284](https://github.com/p4lang/p4c/pull/1284) | @mbudiu-vmw || [#771](https://github.com/p4lang/p4-spec/pull/771) |
| List expressions as left values | [#752](https://github.com/p4lang/p4-spec/issues/752) | @mbudiu-vmw | | |
| Documenting/standardizing the IR | | Chris Sommers | | |
| Useful generics using some form of type constraints | | @jnfoster | | |
| Serializable modifier on struct |  | @hanw | | [p4c#1722](https://github.com/p4lang/p4c/pull/1722) |
| Local type definitions | [#687](https://github.com/p4lang/p4-spec/issues/687) | N/A | |
| Operator overloading, may be useful for supporting newly introduced types | [#616](https://github.com/p4lang/p4-spec/issues/616) | N/A | | |
| Supporting both hit and switch | [#485](https://github.com/p4lang/p4-spec/issues/485) | N/A | | |
| Writable “in” arguments | [#424](https://github.com/p4lang/p4-spec/issues/424) | N/A | | |
| Defining operations on varbits | [#264](https://github.com/p4lang/p4-spec/issues/264) | N/A | | |
| Header stack initializers | [#198](https://github.com/p4lang/p4-spec/issues/198) | N/A | | |
| Named field lists | [#51](https://github.com/p4lang/p4-spec/issues/51) | N/A | | |
| Some form of iterators | [#84](https://github.com/p4lang/p4-spec/issues/84) | N/A | | |
| [Documented in linked p4-spec issue] Conditionals in actions | [p4c#644](https://github.com/p4lang/p4c/issues/644) | @jafingerhut | | [p4-spec#765](https://github.com/p4lang/p4-spec/issues/765) |
| [Merged] Deprecated annotation | | @mbudiu-vmw | 1.2.0 | [#655](https://github.com/p4lang/p4-spec/pull/655) [p4c#942](https://github.com/p4lang/p4c/pull/942) |
| [Merged] Empty tuples | [#282](https://github.com/p4lang/p4-spec/issues/282) | @mbudiu-vmw | 1.2.0 | [#705](https://github.com/p4lang/p4-spec/pull/705), [p4c#1617](https://github.com/p4lang/p4c/pull/1617) |
| [Merged] Position of `default` in `switch` | [#692](https://github.com/p4lang/p4-spec/issues/692) | @mbudiu-vmw | 1.2.0 | [#704](https://github.com/p4lang/p4-spec/pull/704) [p4c#1600](https://github.com/p4lang/p4c/pull/1600) |
| [Merged] Free-form annotations | [#695](https://github.com/p4lang/p4-spec/issues/695) | @liujed | 1.2.0 | p4c#1614](https://github.com/p4lang/p4c/pull/1614), [#724](https://github.com/p4lang/p4-spec/pull/724) |
| [Merged] InvalidParserArgument error | [#743](https://github.com/p4lang/p4-spec/pull/743) | @jafingerhut |1.2.0 | [p4c#1771](https://github.com/p4lang/p4c/issues/1771) |
| [Merged] Statically determining the size of a header | [#660](https://github.com/p4lang/p4-spec/issues/660) | @jafingerhut | 1.2.0 | [#750](https://github.com/p4lang/p4-spec/pull/750), [p4c#1751](https://github.com/p4lang/p4c/pull/1751) |
| [Merged] Int type | [#331](https://github.com/p4lang/p4-spec/issues/331) | @mbudiu-vmw | 1.2.0 | [#706](https://github.com/p4lang/p4-spec/pull/706) [p4c#1618](https://github.com/p4lang/p4c/pull/1618) |
| [Merged] Allow simple structs in headers | [#383](https://github.com/p4lang/p4-spec/issues/383) | @hesingh | 1.2.0 | [p4c#1623](https://github.com/p4lang/p4c/pull/1623) [#719](https://github.com/p4lang/p4-spec/pull/719) |
| [Merged] Intrinsic metadata from P4-14 to P4-16 | [p4c#1694](https://github.com/p4lang/p4c/issues/1694) | @mbudiu-vmw | 1.2.0| [p4c#1704](https://github.com/p4lang/p4c/pull/1704) |
| [Merged] assert and assume | [p4c#1548](https://github.com/p4lang/p4c/issues/1548) | @jafingerhut, @enisah | 1.2.0 | [p4c#1859](https://github.com/p4lang/p4c/pull/1859) |
| [Merged] Slices for signed integers | [#668](https://github.com/p4lang/p4-spec/issues/668) | @jafingerhut, @mbudiu-vmw, @liujed | 1.2.0 | [#701](https://github.com/p4lang/p4-spec/pull/701) [p4c#1619](https://github.com/p4lang/p4c/pull/1619) [p4c#1947](https://github.com/p4lang/p4c/pull/1947) |
| [Merged] Refer to global actions | [#780](https://github.com/p4lang/p4-spec/issues/780) | @mbudiu-vmw | 1.2.0 | [#781](https://github.com/p4lang/p4-spec/pull/781) [p4c#2037](https://github.com/p4lang/p4c/issues/2037) |
| [Merged] `string` type | [p4c#2010](https://github.com/p4lang/p4c/pull/2010) | @mbudiu-vmw | 1.2.0 | [#775](https://github.com/p4lang/p4-spec/pull/775), [p4c#2017](https://github.com/p4lang/p4c/pull/2017) 
| [Merged] logging | [p4c#2010](https://github.com/p4lang/p4c/pull/2010) | @lbanduka |1.2.0 ||
| [Merged] table.apply().miss | [#761](https://github.com/p4lang/p4-spec/issues/761) | @vgurevich | 1.2.0 | [#778](https://github.com/p4lang/p4-spec/pull/778/) |
| [Merged] Structure initializers with named fields | [p4c#1498](https://github.com/p4lang/p4c/pull/1498), [p4c#1951](https://github.com/p4lang/p4c/pull/1951) | @mbudiu-vmw | 1.2.0 |[#717](https://github.com/p4lang/p4-spec/pull/717) |
| [Merged] Implicit casts for enums with types | [774](https://github.com/p4lang/p4-spec/issues/774) | @vgurevich | 1.2.0 | [p4c#2018](https://github.com/p4lang/p4c/pull/2018), [777](https://github.com/p4lang/p4-spec/pull/777) | 
--------------------------------------------------------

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