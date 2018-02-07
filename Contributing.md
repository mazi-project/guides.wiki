The MAZI toolkit is an open-source project and github provides a very nice environment for collaborative work.

Either as a user or developer that wants to contribute to the evolution of the MAZI toolkit, you are very welcome to contribute ideas, feature requests, in the "issues" sections of the different repositories.

* For the main portal page: https://github.com/mazi-project/portal/issues
* For the documentation (this wiki page): https://github.com/mazi-project/guides/issues
* For the guestbook application: https://github.com/mazi-project/guestbook/wiki

Keep only in mind that this is a research project with limited resources and that online discussions need extra care to avoid insulting people.

**Github issues**

Our goal is to transform the "Issues" feature of github to a lively forum where both users and developers can share ideas, propose improvements and features, and get in touch with each other. For this, certain communication rules and structures should be put in place. In the following we present (and open for discussion) some important elements of this collaboration environment.

_Labels_

Every issue will be labelled according to its scope in order to facilitate contributors to find existing issues before creating new ones, and directed quickly to issues that they can contribute.

For now, the "default" github labels are used, but we are in the process of updating them.



_Milestones_

Milestones provide feedback on behalf of the development team, signalling the priority given to a certain issue and the expected time for addressing it.


_Code of conduct_

The MAZI toolkit is free software supported partly by the EU research project MAZI, http://mazizone.eu. The main development team operates in a university environment and is not a commercial software development company. 

So, please consider your feature requests only as suggestions and not literally "requests", and try to communicate in a polite, non-violent, way. One of the big advantages of free software is that it can be forked and different variations could co-exist. If you feel that your vision about the future of this platform is not adequately taken into account and you are not patient to argue about it in this forum, please consider forking as a viable option.


**Documentation for experts**

The documentation for experts (see Code in this repository) is built using the Sphinx tool. So if you want to build locally the documentation, you should first clone the repo, then install sphinx in your machine and finally execute the following inside the guides folder:

`sphinx-build -b html tech/source/ /your_output_folder/ `

Then you will be able to see the html files in your output folder.

Now in order to push these changes to the MAZI repository, you should fork the repository, optionally create another branch, make the changes and then create a pull request.

**Software development**

We will soon provide also useful information to make it easier for developers to participate in the software development process.

