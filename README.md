# Pebble In The Pond: https://github.com/devlinaimer-create/pitp


- Pebble In The Pond is a modern browser based application with Desktop and Mobile support that aims to gamify spontaneous gathering organization.  An end user will
utilize the application if they wish to organize a spontaneous protest, gather a group of like minded individuals to a coordinate position, throw a spontaneous 
"Block Party". It includes a secure messaging platform with a coordination toolkit and planning tools for future less spontaneous gatherings.

- End Users are idenitified by a unique keypair (ed25519) 4096-bits, users are identified by a screen name composed of two random words selected from modern english.
These user identity tags must remain unique in a "Pond"

- An end user will initiate a new gathering by dropping a 'Pebble' (an encypted token with an invite key) into the "Pond" (The Social Group Associated with the Pebble) 
at a specific GPS location, this creates "Ripples" and broadcasts messages to associated end users who may respond with an acceptance to join the "Pond", or reject
the invitation.

- Pebbles may be open invitation to join the pond, targeted at specific users, or a group of users identified by demographics 

-Upon Accepting an invitation the application will: 
  -- Utilize the browsers memory space to create a new unique key/pair that is only valid for the lifetime of the "Pond"
based on the star time and end time embedded in the pebble.
  -- Use the new key pair to establish a secure chat session with the end user that created the pebble. End to End Encryption
  -- Use the new key pair to establish a secure chat session with the other members of the "Pond" (Group Chat) End to End Encryption
     --- Private Messages between Pond Members will also use a new unique key/pair so as to keep private messages separate and encrypted from pond messaging.   

## Code Base: 
The code base for this application will be written in Flutter & React 

## Ponds
Ponds are temporary social constucts that have a defined duration as to limit the amount of data retention. When each pond is terminated all keys assocated directly 
to the pond must be destroyed protecting the data.

Ponds are tightly encrypted utilizing a novel messaging library, no existing messaging libraries should be used to limit dependencies on other tool chains that may
not be as secure. 

Ponds will use multi-layered encryption, the transport tunnel must be encrypted, individual updates to the pond must be encrypted, individual messages must be encrypted.
------- Encypted Transport Tunnel ---------
   **** Separately Encrypted Pond Control Messages ****
   **** Separately Encrypted Pond User Group Messages ****
   **** Separately Encrypted Pond User Private Messages ****
------- Encypted Transport Tunnel ---------

Ponds, when created will create a temporary Certificate Authority that is only valid for the life of the Pond as defined by the Pebble Creator. This should not exceed 
24 hours. This certifciate authority will be used to sign the communications for a Pond's lifetime. The OU for a Pond should be a uinique guid, the CN for a Pond will 
also be a unique guid.

# End Users
No end user central registration will be used.
Each end user will be spontaenously created as a unique identifying key/pair.
End users will either gain positive or negative "Vouch" points based on thier interactions in a "Pond"
Pond participation for a user may be filtered based on "Vouch" point thresholds. (Set by the Pebble creator)
Users may be ejected from an existing Pond participation by the Pebble creator or a group consensus via a voting mechanism. 
End User Vouch points, tied to the user identity keypair is the only user metric that will be stored. It will be stored on the pebble creator's client device in an 
encrypted databse file.
End users will be able to destroy and create a new key pair, but each new key pair will counted and shown in the end users meta data and only shared with the Pebble creator. Pebble creators may set a threshold on how many resets will be excluded or included in the pond. 
Any end user may be a Pebble Creator, but may only have one Pebble Token and Pond active at a time.
If an End User is active in a Pond, they may not create a new Pebble Token, or Participate in any other pond.  They may however elect to amplify the current pond's reach by sending additional ripples to their associates that may not have been notified about the original Pond. These new invitees are still subject to all of 
the filters specified by the original Pebble creator.
When a pebble collapses an encrypted data file of the participant identity key pairs and their vouch point data is shared with all participants. (Block Chain Style) 
All messages associated with a Pond are destroyed once a Pond is completed.  

## Requirements
 - PWA Application with Desktop Browser and Mobile Support
 - Graphical UI
 - Encrypted Communications
 - No Data Retention
 - No Central User Regisration
 
