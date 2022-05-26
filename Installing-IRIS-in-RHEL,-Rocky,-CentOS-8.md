# Background

Related to changes in the release model of CentOS, Red Hat Enterprise Linux (RHEL), Rocky Linux, and CentOS 8 all require additional steps to install IRIS compared to previous versions or Fedora Linux. This is primarily due to the missing osm2pgsql package, which does not have a pre-built version present in the CentOS 8 Extended Packages for Enterprise Linux (EPEL) repository as it did in the CentOS 7 EPEL repo. This may change in the future, but the change to CentOS Stream, creation of Rocky Linux, and role of Red Hat makes the path forward for this very uncertain. Thankfully though it's just one package, so it's easy enough to build it from source and move along.

# Prep: Installing PostgreSQL and PostGIS
PostGIS is not included in the standard RHEL/Rocky/CentOS repositories, but PostgreSQL provides a repository for it. It's also advised to use PostgreSQL's repository generally since it provides packages for more recent versions of PostgreSQL.

First, add PostgreSQL's repository:
```
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```

Enable the EPEL and PowerTools repositories:
```
sudo dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm
sudo dnf install dnf-plugins-core
sudo dnf config-manager --set-enabled powertools
```

Disable the default PostgreSQL AppStream repository:
```
sudo dnf -qy module disable postgresql
```

Install the latest stable version of PostgreSQL (14 as of the time of writing):
```
sudo dnf install postgresql14-server
```

You will also need to initialize the database cluster and enable/start the service:
```
sudo /usr/pgsql-14/bin/postgresql-14-setup initdb
sudo systemctl enable postgresql-14.service 
sudo systemctl start postgresql-14.service
```

Finally, install the latest version of PostGIS (3.2 in this case) for the version of PostgreSQL you installed:
```
sudo dnf install postgis32_14
```



# TODO
Notes on installing IRIS in RHEL/Rocky Linux/CentOS 8, which is missing a package for osm2pgsql, requiring it to be built from source.
