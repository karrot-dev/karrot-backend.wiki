A group is...

# Examples

* vegan Berlin
* refugee help Brooklyn
* Madrid BMX Fans

# Top level features/modules

* [[Crowdsourcing]]
* [[Sharing]]
* [[Wall]]
* [[Milestone]]
* events (?)

# Data/metadata fields

Field               | Stored where?  | Notes
--------------------|----------------|--------------------------------------------------------------------
name                |                |
description         |                |
picture             |                | Predefine sizes?
category            |                | (still to decide which ones there will be)
keywords            |                |
region              |                | (world (default), country, state, city, region, district or street)
visibility (?)      |                | _see below_

# Relations

Can belong to a [[Community]] (?).

Related Thing            | Relation type | Optional? | Notes
-------------------------|---------------|-----------|-----------------------------------------------------------
[[Community]]            | belongs to    | optional  | Would have logo of community on the page for it
[[Wall]]                 | has/owns one  |           |

# Visibility

Name           | Notes
---------------|-------------------------------------------------------------------------------------------------------------
public         | anyone can join and see allready everything without being a member
closed         | anyone can request to join, but only members see content except for description, header photo, name of group, crowdsourcing & share modul depening on settings
private        | nobody sees the group, not searchable - invite only by admin or members

# Roles

There are 3 default roles. The `master admin` would be able to define new custom roles just for that group, selecting from the list of actions.

Name               | Notes
-------------------|------------------------------------------------
`master admin`     | there can only ever be one for a given group
`admin`            | 
`member`           | normal user

# Actions

Action                           | Who                                                  | Notes
---------------------------------|------------------------------------------------------|---------------------------------------------------------------------------------------------
create                           | any registered user                                  | user automatically becomes the `master admin` of group
reassign `master admin` role     | `master admin`                                       |
destroy                          | `master admin`                                       |
assign user as an `admin`        | `master admin`                                       |
accept member request            | `admin`+                                             | (when the group is not public (?) and someone has requested access)
invite members                   | `admin`+                                             |
remove member                    | `admin`+                                             |
create `event`                   | `admin`+                                             |
create `milestone`               | `admin`+                                             | not sure what a milestone is?
create/edit `crowdsourcing`      | `admin`+                                             |
moderate                         | `admin`+                                             | delete comments/posts
edit group                       | `admin`+                                             | rename group, change description, change picture, change category of group, keywords, change region
post content                     | `member`+                                            | text/picture/doodle/question
"share" group                    | can be shared to own profile or another page/profile | only if the group is not invite only

# Notifications

Each member can choose which type of notifications they want to receive about the group.

Name                    | Notes
------------------------|-----------------------------
only admin posts        |
all posts               |
connect peoples posts   |

# Group merging

In the future some rules around group merging will allow two groups to merge.

Probably, it would work that there is a major group and a minor group. The minor group merges into the major group. The `master admin` of the major group remains `master admin` of the merged group. The `master admin` of the minor group becomes an `admin` of the merged group.

# DB Model

How it is stored in the db...

# Questions

- what does this mean: "admins of group can start crowdsourcing (need) or share module (give) and define if visible only for members or everyone"
  (and seems like crowdsoucing/share thing has it's own visiblity settings seperate to the group?)

- yeahhh so I can have a big group of people all concerned into vegan life style and I want somebody who takes care of the website, but only if the user hast 90% of reliability rate for example - this means, that even so I see the request for "Webmaster" I can not click on the "you?" button in the crowdsourcing module and if I hoover over it, the info will be: "Sorry, You dont meet the requirement [naming the requirement which is not fullfiled] for offering ..[the skill/thing/ressource].. is not available for you.