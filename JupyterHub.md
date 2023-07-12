- [Topology](#topology)

# Topology

As mentioned above, the current implementation of `Jupyterhub` uses `dockerspawner` to create a container for each user, uses `NAS` to store the user's `home` where `/.ssh` and `/work` are mapped to the container, and uses `LDAP` for authorization and provisioning.

The topology below is a typical view of `jupyter` users.

![](imgs/topology-jupyterhub.png)

When a user accesses the service, `Jupyterhub` will handle the preliminary procedure, which is authentication and container creation. At authentication, users provide their a credential (username and password) which `Jupyterhub` will validate with the `LDAP`. If the credential is correct, `LDAP` returns the user's information needed for container creation. The list of available docker images is shown. The container creation spawns a container base on the selected image, map `/.ssh`, `/work` from the user's `home` directory which is provided from `NAS` (We choose not to map `~` to prevent conflict from different kernels), and map SSH port (provisioning from `LDAP`). Once the container is spawned, `Jupyterhub` sends users a cookie for accessing the container. Thus, the user is no longer needed to contact `Jupyterhub`

This implementation provides the benefits we are seeking for.
1. It encourages experimenting with libraries.
2. Each user is isolated from the other.
3. We can give them `sudo` privilege under their container.
4. Works are stored in `NAS`. Thus, `Jupyter` service has redundancy.