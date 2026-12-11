# Webapp authentication

## One owner per Elnox

Signing in to Elnox controls who can open the Webapp. It does **not** create a separate Elnox user. Anyone you let in acts as the owner, with access to the same chats, memory, agent tools, and terminal. Only grant access to someone you would let act as you on that machine.

### Why Elnox shows a warning

An identity provider can admit more than one account. Elnox cannot see which accounts your provider has allowed, so the warning can appear even if you have already restricted sign-in to yourself. Check the app’s access settings in your identity provider. If other people need their own Elnox, give them a separate instance with an appropriate isolation boundary, such as a separate OS account or virtual machine. An Elnox profile under the same OS account is not a security boundary.

This page explains the owner warning. It is not a guide to exposing the Webapp to the public internet.
