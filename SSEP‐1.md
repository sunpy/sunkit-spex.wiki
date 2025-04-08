# SSEP-1 - SSEP Definition, Purpose and Process

| SSEP          | 1                                                     |
|---------------|-------------------------------------------------------|
| Title         | SSEP Definition, Purpose and Process                  |
| Author(s)     | [First Last](https://orcid.org/0000-0000-0000-0000)   |
| Contact Email | <me@myemail.org>                                      |
| Date-created  | YYYY-MM-DD                                            |
| Date-updated  | YYYY-MM-SS                                            |
| Type          | < Process \| Standard \| Informational >              |
| Discussion    | link to discussion if available                       |
| Status        | < Discussion \| Accepted \| Implemented \| Rejected > |

## What is a SEP?

SSEP stands for Sunkit-Spex Enhancement Proposal. A SSEP is a design document modeled after SEPs, APEs, PEPs, NEPs 
etc which describes a new sunkit-spex feature, process, or major changes to existing processes or features. 
The purpose of the document is to present a concise technical specification and rationale for the new feature or change.
SSEPs are open and structured way of working on improments to sunkit-spex and offer the community a chance to review and
comment on the proposal. Further SSEPs serve as a record of major design decisions taken in sunkit-spex, which can be 
useful in the future when things are re-discussed or new proposals to do things differently arrive.

Anyone can submit an SSEP.

Changes that typically require a SEP

* major new features in sunkit-spex
* major changes to the user-facing API
* major refactoring of the backend 

Changes that do not typically require a SEP

* bug fixes
* minor enhancements
* maintenance 

## SEP Types

There are generally three types of SEP.

* **Standard**: This SSEP introduces and describes a new feature or changes to an existing feature (e.g. API change). 
The purpose of this type of SSEP is to be at first a proposal and eventually mature into a design document
(if accepted). It is generally a good idea for a Standard SSEP to come before any code has been written.

* **Process**: This type of SSEP describes a new process or a change to an existing process in the management of the 
sunkit-spex project. Examples include procedures, guidelines, changes to the sunkit-spex decision-making process or 
management structure, and changes to the tools or environment used in sunkit-spex. Any meta-SSEP 
(proposed changes to the SSEP process) is also considered a Process SEP.

* **Informational**: This SSEP provides information and does not introduce any new features or changes nor describes 
a new process.


## SSEP Workflow

### Creation

SSEPs should contain a concise description of a single new idea or proposal. SSEPs are generally not necessary for small
enhancements through a SSEP may sometimes be necessary. A SSEP begins its life as a proposal. Legibility, organization, 
and focus are key features of a successful SSEP. SSEPs can be rejected out-right if they lack any of those 
characteristics. All SSEPs must identify a champion (usually the author) whose job it is to present and defend the 
proposal. It is generally a good idea to discuss the new idea with the community before going to the trouble of writing 
a SSEP in order to gauge general opinion however, it is not required.

All SSEPs creators should begin with the SSEP template which is stored as SSEP-template.md. All SEPs are stored in the 
sunkit-spex repository. SSEP are written with markdown.

> [!NOTE]
> Should they be markdown or rst and should they be in main repo or seperate - unless we have lots I'd suggest rst and main repo

### Amending a SSEP

If a topic is already covered by an existing SSEP and the change is not a major one than it is appropriate to propose an 
amendment to an existing SSEP. All the usual rules apply and processes apply to the amendment of a SSEP as for the 
creation of a new SEP.

### Submission

All new SEP should be submitted into the sunpy/sunpy-SEP repository by pull request.

> [!NOTE]
> Should they be markdown or rst and should they be in main repo or seperate - unless we have lots I'd suggest rst and main repo


### Review Process

Once an SEP is submitted, as a pull request to the sunpy-SEP repository, it will be discussed via normal development 
channels. Once an SEP is accepted, its implementation can be reviewed through the usual process. Once the implementation 
is complete and accepted the status of the SEP shall be changed to implemented.

> [!NOTE]
> Should they be markdown or rst and should they be in main repo or seperate - unless we have lots I'd suggest rst and main repo

* **Discussion**: This means that SSEP is currently being considered and a decision has not been made.
* **Accepted**: The SSEP has been accepted, and it will be assigned a number and merged into the repository. A decision 
rationale must be drafted and added to the SSEP. If the SEP is of the Standard type then it can now be implemented.
* **Implemented**: Only valid for a Standard SSEP. This status means that the feature discussed in the SSEP is
implemented and has been merged into the main sunkit-spex repository.

* **Rejected**: The SEP has been rejected. A decision rationale should be provided and the SEP  should still be assigned
a number and merged in order to close the issue. It should be noted that a future SEP can supersede the decision.

## SSEP Template

Also stored in SSEP-template.md

```text
# SSEP-num -- SEP Title

| SSEP          | num                                                 |
|---------------|-----------------------------------------------------|
| Title         | SSEP Title                                          |
| Author(s)     | [First Last](https://orcid.org/0000-0000-0000-0000) |
| Contact Email | <me@myemail.org>                                    |
| Date-created  | YYYY-MM-DD                                          |
| Date-updated  | YYYY-MM-SS                                          |
| Type          | < Process \| Standard \| Informational >            |
| Discussion    | link to discussion if available                     |
| Status        | < Discussiom \| Accepted \| Implemented \ Rejected >              |

## Introduction

A short description of the SEP including a statement of the problem the SEP is seeking to solve

## Detailed Description

If this is a standard SEP this section should contain usage examples.

## Decision Rationale

This is a great idea because...
```