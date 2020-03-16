# PSA Implementation Notes and Status

As of March, 2020, the open source compiler `p4c-bm2-psa` can compile some small P4 programs written using the PSA architecture, but there is still a significant amount of work to be done before most people would consider it ready for wide use.

A team of students at Cornell made some significant progress in early 2019 to advancing the number of PSA programs that can compile, and the resulting compiled program run on the BMv2 `simple_switch` process.

+ A [Google Docs presentation](https://docs.google.com/presentation/d/1kA3IhNOALJ0mgnWDIvbGw4xtveQ_ox8gstf8YppFe6g/edit?usp=sharing) they created explaining what they did, and what remains to be done.
+ A [Pull request for the p4lang/behavioral-model repository](https://github.com/p4lang/behavioral-model/pull/779) with some notes on extending `simple_switch` to support other architectures, written by one of the Cornell team members, Derek So.

To see examples of PSA architecture programs that compile, and can pass some packets through correctly, look in the p4lang/p4c repository's directory `testdata/p4_16_samples` for files who names match the pattern `psa*-bmv2.stf`, and the corresponding file names with `.stf` replaced with `.p4`.

The following Github issues explain some of the simplest kinds of things that do not currently work, most with example P4 programs as attachments:

+ [p4c issue #1827](https://github.com/p4lang/p4c/issues/1827)
+ [p4c issue #1918](https://github.com/p4lang/p4c/issues/1918)
+ [p4c issue #1919](https://github.com/p4lang/p4c/issues/1919)

# Meeting Minutes

- [Jun 26, 2017](https://github.com/p4lang/p4-spec/wiki//PSA-meeting-minutes:-Jun-26,-2017)
- [Jul 10, 2017](https://github.com/p4lang/p4-spec/wiki//PSA-meeting-minutes:-Jul-10,-2017)
- [Jul 24, 2017](https://github.com/p4lang/p4-spec/wiki//PSA-meeting-minutes:-Jul-24,-2017)
- [Aug 7, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-meeting-minutes:-Aug-7,-2017)
- [Aug 21, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Aug-21,-2017)
- [Sep 7, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Sep-7,-2017)
- [Sep 18, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Sep-18,-2017)
- [Oct 4, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Oct-4,-2017)
- [Oct 18, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Oct-18,-2017)
- [Nov 1, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Nov-1,-2017)
- [Nov 15, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Nov-15,-2017)
- [Dec 6, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Dec-6,-2017)
- [Dec 20, 2017](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Dec-20,-2017)
- [Jan 17, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Jan-17,-2018)
- [Jan 31, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Jan-31,-2018)
- [Aug 1, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Aug-1,-2018)
- [Aug 15, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Aug-15,-2018)
- [Sep 12, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Sept-12,-2018)
- [Sep 26, 2018](https://github.com/p4lang/p4-spec/wiki/PSA-Meeting-Minutes-Sep-26,-2018)

# Tutorials
- [Resubmit](https://github.com/p4lang/p4-spec/wiki/How-to-do-resubmit-in-PSA%3F)

# Traffic Management SubWG Meeting Minutes

[Google Drive Folder](https://drive.google.com/open?id=1sXdBN5GX1PCNmUymSHkEbW7Bu5Fu33_O)
- Oct 18, 2018: [Slides](https://drive.google.com/open?id=1eCOHO67KYyfwcowDhJ5U6GJ1S1FplTYI), [Minutes](https://drive.google.com/open?id=1c9ohBIeIdTlj3_Xr57Pl6YnipsWtZoiTUzJVAlNZe_M)
- Nov 1, 2018: [Slides](https://drive.google.com/open?id=1g5iqiolprtiB1xF24Jvye5PQpiHEiW-9), [Minutes](https://drive.google.com/open?id=1G8Okd0gZeSFUkPLN9mgw23ThZBFkyeSBxQWXK2rIpwQ)
- Nov 15, 2018: [Slides](https://drive.google.com/open?id=1ODLc7X0S5suJFWWq4Xul8mUPDVwAUeyo), [Minutes](https://drive.google.com/open?id=1n0iPfLMB9QQik7WztY1vnvtQ-zkpaK4YeRqldiUBqLY)
- Nov 29, 2018: [Slides](https://drive.google.com/open?id=1QixnngpT5dR2CqX-UD2cuEptHKvSyIet), [Minutes](https://drive.google.com/open?id=1SbqyxhKJ900XwRhq3yIUPqw-3r9hJgt19JVaVrOzKn4)
- Dec 12, 2018: [Slides](https://drive.google.com/open?id=1GLdVjso9yQ5fhlOt7J0Ho9I2deo2C-5F), [Minutes](https://drive.google.com/open?id=1Ow7acrM0b_v6Rq8I8k8MyvBJBm-pWmU-K1nIEs1Uz6A)
- Jan 10, 2019: [Slides](https://drive.google.com/open?id=1zKxXP93B2yNj5HW-FR06tTuhtfWp0xtX), [Minutes](https://drive.google.com/open?id=1nFuO9D3bfHvcc2LdrcAfhTi4G1MHOTe80LA9QFiDLKU)
- Jan 24, 2019: [Slides](https://drive.google.com/open?id=1DkidawLMSCnRnjS1qOa1dDBds9QucyWZ), [Minutes](https://drive.google.com/open?id=1_Hc_FcKlX2D0FhNBynhnodyGS0twX_81gNnwacpex3M)
- Feb 21, 2019: [Slides](https://drive.google.com/open?id=1TrG8ALFSwso0BpXkTY-Nc_Q-AeYA_JPa), [Minutes](https://drive.google.com/open?id=1fAr94tTVSJnzGfXWs96GVpxo30iT08yhCNI3vS5msDg)
- March 7, 2019: [Slides](https://drive.google.com/open?id=1-QF8V7jp35OKivi04BGpptnI9GbG9h7U), [Minutes](https://drive.google.com/open?id=1jhtIXjY0f5aX4AJ95MhmI5VylDXiiKMD_xFF6pvu9aE)
