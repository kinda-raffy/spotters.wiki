This section contains some contextual, but not strictly required, information about the project. For the moment, these subjects are limited. However, we expect them to multiply as the project grows in scope and capability.

- [**Structure**](#structure)
  - [**Submodules**](#submodules)

## **Structure**

### **Submodules**

Some of the project dependencies are installed as submodules in the repository. This is due to the rolling release of these dependencies, namely the `spot_ros` and `spot_wrapper` packages. Since the hardware and software of the Spot platform will change over time, these dependencies need to be continuously updated and integrated to enable Spotters to interface with the most recent Boston Dynamics SDK.

The `spot_ros` and `spot_wrapper` submodules are held in their respective forks under the Github user `kinda-raffy`, who owns this repository. Within these forks, there is a primary synchronization branch (which corresponds to the `master` or `main` branch of the source repository) and a secondary `dev` branch. Since we need to extend these dependencies ourselves, our version of these dependencies gets pushed to the `dev` branch. As the respective third-party maintainers develop and integrate updates into their base repositories, our forked repository is notified, and pull requests from the synchronisation branch are made to update our `dev` branch. This ensures our versions of these dependencies will remain updated as long as they are maintained.

By default, the Spotters submodules are latched to the `dev` branches of their respective remote repositories. The command `git submodule update --remote` will update the most recent commit on the remote `dev` branch. Due to the difficult nature of integrating dependencies altered by separate parties (updated by their creators and modified by us), some knowledge of Git submodules is required to work with the Spotters project.