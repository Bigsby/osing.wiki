# Zero-based Kernel

I've always been interested in how things work and, when working as a developer, what is done for me, that "simplifies" my job, by tools and frameworks. Here I'll share findings and tests in the process of understanding the whole kernel (Operating System) business.

## The Story

#### [0.0 Intro](0.0%20Intro)
#### [0.1 The Tools](0.1%20The%20Tools)
#### [0.2 Computing Basics](0.2%20Computing%20Basics)
##### [0.2.1 Base 2](0.2%20Computing%20Basics#021-base-2)
##### [0.2.2 Physics](0.2%20Computing%20Basics#022-physics)
##### [0.2.3 Units & Conventions & Notation](0.2%20Computing%20Basics#023-units--conventions--notation)


#### [1.0 Before the Light](1.0%20Before%20the%20Light)
#### [1.1 Empty boot sector](1.1%20Empty%20Boot%20Sector)
##### [1.1.1 No Magic](1.1%20Empty%20Boot%20Sector#111-no-magic)
##### [1.1.2 Bootable Sector](1.1%20Empty%20Boot%20Sector#112-bootable-sector)
#### [1.2 Something Boot Sector](1.2%20Something%20Boot%20Sector)
##### [1.2.1 Where Am I?](1.2%20Something%20Boot%20Sector#121-where-am-i)
##### [1.2.5 Empty Boot Sector on *VirtualBox*](1.2%20Something%20Boot%20Sector#125-empty-boot-sector-on-virtualbox)
##### [1.2.6 Ever looping Boot Sector](1.2%20Something%20Boot%20Sector#126-ever-looping-boot-sector)