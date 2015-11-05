TinyFS is the format used by the TinyOS filesystem. 

Of particular interest is that, in Virtual Machines, the disks are self-expandable. So, when a byte is saved in a position higher than the image size, the image is expanded to match that location. If a byte is read from a position higher than the image size, the disk controller reads `0x00` and the image is not expanded.

# Filesystem format (lower level)

The image is divided in clusters of 4 MB each. Each cluster is divided in 1024 sectors of 4 kB each.

The first sector of each cluster contains the index, and the other 1023 clusters contain data.

![](http://i.imgur.com/qdm09Un.png)

The index is a group of 1024 structures of 4 bytes each, one for each sector in the cluster. The format of each index structure is:

![](http://i.imgur.com/dOWLxSk.png)

The fields in the index are:

| Field | Description |
|-------|-------------|
| Type  | `0` = no data; `1` = first sector of this entry; `2` = continuation |
| Next sector | When the entry is larger than one single sector (4 kB), the next sector where the entry continues is indicated here |
| Next cluster | Same, but for cluster |


# Filesystem format (higher level)

The filesystem is composed of entries, that can be a file or a directory.

The sectors of a file will simply contain the data of the file.

Directories will be composed of a index of structures in the following format:

![](http://i.imgur.com/TwzVD31.png)

Where:

| Field          | Description                                      |
|----------------|--------------------------------------------------|
|  FI            | File information (see image). The OS can also use this field to identify the end of the records: this field then will be `0x00` |
|  FL            | Filename length, in bytes (no zero terminator)   |
|  sector        | Cluster and sector of the beginning of the entry |
|  file size     | Entry size, in bytes                             |
|  date created  | Entry creation date, in Unix format              |
|  date modified | Entry modification date, in Unix format          |
|  filename      | Variable length field, containing the file name without zero terminator |


# Special sectors

The following sectors have special meaning:

|Cluster|Sector| Description                               |
|-------|------|-------------------------------------------|
|   0   |   1  | Disk information                          | 
|   0   |   2  | Root sector (sector of the directory `/`) |

The disk information will contain the following records:

| Bytes  | Description                                     |
|--------|-------------------------------------------------|
|`00..03`| Filesystem format (`0x00` = tinyfs)             |
|`04..07`| Boot sector (if `0x00`, then disk not bootable) |
|`08..0F`| Disk maximum size, in bytes                     |
|`10..17`| Disk used space, in bytes                       |
|`18..2F`| Disk name                                       |
|`30..33`| Size of the root sector                         |
|`34..37`| Root sector creation date                       |
|`38..3B`| Root sector modification date                   |