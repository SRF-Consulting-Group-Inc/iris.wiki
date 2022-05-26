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

# Installing osm2pgsql
[osm2pgsql](https://osm2pgsql.org/doc/install.html) will have to be installed from source. It is recommended to use the most recent release version, rather than the active version from GitHub, which may not be stable. The latest release version can be found [on the GitHub project page](https://github.com/openstreetmap/osm2pgsql/releases/latest), along with [detailed build instructions](https://github.com/openstreetmap/osm2pgsql#building)

Download the latest release (1.6.0 as of time of writing) right to the server:
```
wget -O osm2pgsql-1.6.0.tar.gz https://github.com/openstreetmap/osm2pgsql/archive/refs/tags/1.6.0.tar.gz
```

Unpack the archive and enter the project directory:
```
tar zxf osm2pgsql-1.6.0.tar.gz
cd osm2pgsql-1.6.0/
```

Install dependencies:
```
sudo dnf install cmake make gcc-c++ boost-devel expat-devel zlib-devel bzip2-devel postgresql14-devel proj-devel lua-devel pandoc
```

Use CMake to build the Makefiles in a new directory:
```
mkdir build
cd build
cmake ..
```

Build with make:
```
make -j $(nproc)
```

The man page can be built with:
```
make man
```

Finally, install with:
```
sudo make install
```


# TODO
Notes on installing IRIS in RHEL/Rocky Linux/CentOS 8, which is missing a package for osm2pgsql, requiring it to be built from source.
