<p>
<a href="#Contributing_to_the_IBM_DB_Ruby_project">Contributing to the IBM_DB Ruby project</a><br>
    &nbsp;&nbsp;&nbsp;&nbsp;<a href="#Overview">Overview</a><br>
    &nbsp;&nbsp;&nbsp;&nbsp;<a href="#Why_Contribute">Why Contribute?</a><br>
    &nbsp;&nbsp;&nbsp;&nbsp;<a href="#General_Contributions_Requirements">General Contributions Requirements</a><br>
    &nbsp;&nbsp;&nbsp;&nbsp;<a href="#Legal_Issues">Legal Issues</a><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#One-Time_Contributors">One-Time Contributors</a><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="#Ongoing_Contributors">Ongoing Contributors</a><br>
</p>

<p>
<a name="Contributing_to_the_IBM_DB_Ruby_project"></a><h3>Contributing to the IBM_DB Ruby project</h3><a href="#Contributing_to_the_IBM_DB_Ruby_project"></a>
<a name="Overview"></a><h3>Overview</h3><a href="#Overview"></a><br>
</p>

This section provides the guidelines for contributing code to the IBM_DB Ruby project.

1. <a href="#Why_Contribute">Why Contribute?</a> section discusses the benefits of contributing code to IBM_DB Ruby project.

2. <a href="#General_Contributions_Requirements">General Contributions Requirements</a> section discusses the conditions a contribution needs to satisfy in order to be considered for inclusion.

3. <a href="#Legal_Issues">Legal Issues</a> section discusses the legal implications of your contribution.

<a name="Why_Contribute"></a><h3>Why Contribute</h3><a href="#Why_Contribute"></a><br>

IBM_DB Ruby project allows Ruby based applications to use DB2 and Informix (IDS) Data Servers. Our goal is to provide top of the line support on all widely used platforms. By contributing your code to IBM_DB Ruby project, you will get the benefit of continuing improvement by the team and the community, as well as testing and multi-platform portability. In addition, it saves you from having to re-merge your own additions into IBM_DB each time you upgrade to a new release.
<a name="General_Contributions_Requirements"></a><h3>General Contributions Requirements</h3><a href="#General_Contributions_Requirements"></a><br>

We will be glad to take a look at the code you wish to contribute to IBM_DB Ruby project. We cannot guarantee that the code will be included. Contributions of general interest and written according to the following guidelines have a better chance of becoming a part of IBM_DB Ruby project. For any significant new functionality, contact the IBM_DB Ruby project development team through IBM_DB Ruby git hub page ( https://github.com/ibmdb/ruby-ibmdb/issues ) first, and discuss the features, design and scope of the possible contribution. This helps ensure that the contribution is expected and will be welcome, that it will fit in well with the rest of IBM_DB Ruby project, and that it does not overlap with other development work that may be underway. For Bug Fixes, open a defect in the IBM_DB Ruby git hub issues page https://github.com/ibmdb/ruby-ibmdb/issues and attach your patch to it. While you are considering contributing code to IBM_DB Ruby project, make sure that the legal terms are acceptable to you and your organization. Here are several things to keep in mind when developing a potential contribution to the IBM_DB Ruby project: <br>
1. During implementation, try to mimic the style already present in the IBM_DB Ruby project source code. <br>
2. Always provide enough test code and test cases. It is endeavor that the drivers/adapters are well tested. Make sure that your tests are integrated into test suite. New tests and the complete test suite should pass or give expected results. <br>
3. Test on more than one platform. It is good to combine testing on Windows with testing on Linux, Mac OS X or another Unix platform. It is always good to try to mix big and little endian platforms. <br>
4. Each contribution should contain everything that will allow building, testing and running IBM_DB with the contribution. This usually includes: source code, build files and test files.
<a name="Legal_Issues"></a><h3>Legal Issues</h3><a href="#Legal_Issues"></a><br>

In order for your code to be contributed, you need to assign to IBM joint copyright ownership in the contribution. You retain joint ownership in the contribution without restriction. (For the complete set of terms, please see the forms mentioned below.) 

The sections below describe two processes, for one-time and ongoing contributors. In either case, please sign the form(s) [ https://github.com/ibmdb/ruby-ibmdb/tree/master/CLA_DOCS ] and send the scanned copy to IBM (opendev@us.ibm.com) for review. After review, IBM team will look at the code for evaluation. Please consult a legal representative if you do not understand the implications of the copyright assignment.
<a name="One-Time_Contributors"></a><h3>One-Time Contributors</h3><a href="#One-Time_Contributors"></a><br>

If you would like to make a contribution only once or infrequently, please use the IBM_DB Ruby Joint Copyright Assignment – onetime contribution form. The contribution will be identified by a bug ID which is unique to the contribution and entered into the form. Therefore, please make sure that there is an appropriate bug (or Request For Enhancement) in the IBM_DB Ruby git issues database (https://github.com/ibmdb/ruby-ibmdb/issues), or submit one.

The code contribution will be evaluated by IBM team. The IBM team may request updates, for example for better conformance with the IBM design principles, coding and testing guidelines, or performance. Such updates can be contributed without exchanging another form: An IBM team member commits related materials into the git  repository using the same bug ID that was entered into the copyright assignment form.
<a name="Ongoing_Contributors"></a><h3>Ongoing Contributors</h3><a href="#Ongoing_Contributors"></a><br>

If you are interested in making frequent contributions to the IBM_DB Ruby project, then the IBM team may agree to invite you as an ongoing contributor. Ongoing contributors may be individuals but are more typically expected to be companies with one or more people (“authors”) writing different parts of one or more contributions.

In this case, the relationship between the contributor and the IBM team is much closer: One or more authors belonging to the contributor may have commit access to the IBM_DB Ruby project’s git hub repository. With this direct access come additional responsibilities including an understanding that the contributor will work to follow the technical guidelines for contributions, and agreement to adhere to the terms of the copyright assignment forms for all future contributions.

The process for ongoing contributors involves two types of forms: Initially, and only once, an ongoing contributor submits a IBM_DB Ruby Joint Copyright Assignment – ongoing contributor form agreeing to essentially the same terms as in the one-time contributor form, for all future contributions.

The contributor must also send another form, Addendum to IBM_DB Ruby Joint Copyright Assignment for ongoing contributor: Authors, for the initial set and each addition of authors to IBM_DB Ruby contributions, before any contributions from these authors are committed into the IBM_DB Ruby projects’ git repository. (Only new, additional authors need to be listed on each such form.) The contributor agrees to ensure that all of these authors agree to adhere to the terms of the associated Joint Copyright Assignment by Ongoing Contributor Agreement.

Some of an ongoing contributor's authors may be given commit access to the IBM_DB Ruby project’s git repository. Their committer IDs need to be established before completing the Authors Addendum form, so that these committer IDs can be entered there. (The committer IDs will be activated only after the form is received.)

Committer authors commit materials directly into the appropriate parts of the IBM_DB Ruby project’s git repository. Contributions from an ongoing contributor are identified by their association with the contributor's committer IDs. 