**Staff users** are users who can log in to the administrative section of the site, visible from their user menu:

![user-menu-with-admin](https://cloud.githubusercontent.com/assets/124687/14819638/0abe4c02-0b91-11e6-9094-8befd72c8a72.png)

The Hive Directory has three main types of staff users:

* **City Editors** are the least privileged type of staff user. They have the ability to change any user or organization that is part of a specific Hive city. Most staff users should probably be City Editors.

* **Multi-City Editors** can change any user or organization in *any* Hive city. This is useful for individuals who need to create new Hive cities, or whose purview isn't limited to a single city. Few staff users should be Multi-City Editors.

* **superusers** can basically do anything, including creating new City Editors and Multi-City Editors. *Very* few users should be superusers.

Please observe the [principle of least privilege](https://kb.iu.edu/d/amsv) and give users only the level of access they absolutely need. It's not just for security: users with fewer privileges are also presented with a simpler administrative user interface, so life is less confusing for them, too.

Here's a diagram illustrating how to set up a user as staff:

![hive-directory-admin](https://cloud.githubusercontent.com/assets/124687/14819518/8483e5ac-0b90-11e6-8229-5864d2569f84.png)
