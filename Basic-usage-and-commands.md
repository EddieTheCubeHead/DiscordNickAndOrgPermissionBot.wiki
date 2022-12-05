# Using this bot

This bot was created based on a request for specific kind of discord server. This bot is meant to help moderate a server, which consists of multiple semi-independent sub-organisations of a single parent organisation. In this guide, these sub-organisations will be referred to as 'organisation' in the further parts of this guide.

The idea is to have independent channel categories for each sub-organisation that they can freely moderate themselves. All new joining members need to apply to join one of the sub-organisations and provide their real name in the application process. Only the members whose joining application has been approved can participate on the server. The server will also have a common category for all members that are part of any sub-organisation.

This guide has three parts. [Setup](#Setup) will guide you through setting this bot up briefly. Prior experience of hosting discord bots in general is expected here. [Basic usages](#BasicUsages) will go through the different commands and usage flows of the bot. Finally [commands](#Commands) contains short explanations of all the commands the bot offers in alphabetical order.

Note: Currently the bot translations are Finnish. The translations can be found in 'phrases.json'. I might provided 'phrases_en.json' in the future to serve as an example for non-finnish users.

# Setup

## Running the bot

You can either run the bot with docker or without. If you use docker you should edit docker-compose.yml to include a bot token you have fetched from the [discord developer dashboard](https://discord.com/developers/applications) and the server id of the server you want the bot to moderate. You can find instructions for fetching the server id [here](https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-).

If you are running the bot without docker you should provide these two secrets as raw text files named 'TOKEN.txt' and 'GUILD.txt' in the root folder of the bot.

## Setting up the server

### Admin channel

Once you have the bot up and running you should setup a channel in your server to be the admin channel of the bot. All notifications about applications to join an org by server members will be sent to this channel and it's recommended to hide the channel from anyone but server administrators. The bot will give rights to the channel to users you add as bot moderators/admins later automatically. To register the channel use the command [register-admin-channel](#register-admin-channel).

### General permissions

For the usecase this bot is designed for (all server users need to be part of one suborganisation of the organisation running a server and they need to get approval from their suborganisation admins before joining), you should only have three general channels in the server when you set it up. One should be readonly lobby, that displays the new arrivals, one should be the aforementioned admin channel and one should be a channel that can be used to send the [join](#join)-command to apply to join an organisation created by the bot. The lobby and the channel to send the join commands can also be combined. You should also disable the ability to manually edit own nicknames for server members.

Note: the bot may transition away from needing a channel to send the join command once discord's interactions-API supports dropdown-selects in modals.

### Create your first organisation

To setup your first organisation for the server use the command [add-org](#add-org) and give it the name of the org to add in the 'org_name' parameter. The bot will create you a role and an empty channel category for that organisation. The first time the bot is used the bot will also create a general category for all users who have successfully applied and been registered to any organisation in the server. All the categories the bot creates are empty but with correct privileges set so you can freely add both text and voice channels inside them and only the organisation members can see and use them (or in the case of the general category, all members of any organisation). You should not manually edit the roles or categories created by the bot.

# Basic usages

Once you have setup the server based on the guidelines in the [setup](#setup)-part of this guide, you can start using your server like you would use a normal discord server. This part of the usage guide will go through the normal flows you will encounter while using the bot.

## Adding organisations

Adding organisations happens with the [add-org](#add-org)-command, like described in [setup - setting up the server - create your first organisation](#CreateYourFirstOrganisation). The command takes the name of the organisation as an argument and is only usable by people with discord server administrator rights or admin level permissions in any organisation created by the bot (see [basic usages - set organisation permissions for user](#SetOrganisationPermissionsForUser)).

Creating an organisation will also create a role and a channel category with the name of the organisation. If a role or a category with the exact name of the organisation exists on the server, the bot will connect that to the added organisation instead, and in the case of channel category, update the rights to the category accordingly.

## New member joining

New joining members should apply to join the organisation they are a part of with the command [join](#join). For now you need to provide a channel they can do this in (see [setup - setting up the server - general permissions](#GeneralPermissions)). This will probably change when the discord interactions-API is updated to support dropdown selects in modals.

Joining an organisation happens with the [join](#join)-command. The command takes the name of the organisation you want to join as an argument. If you are joining an organisation for the first time the bot will prompt for your name. This will be sent to the server moderators as a part of your joining application. If you are already a member of an organisation on the server, the name prompt will be skipped.

Your application including your name will be sent to the server admin channel where the org moderators may approve or reject it. Once your application is either approved or rejected, you will be sent a message.

## Approving or rejecting a member application

Applications from members to join an organisation will be sent to the bot admin channel (see [setup - setting up the server - admin channel](#AdminChannel)). To approve a joining application you will need to have discord server administrator rights, have moderator permissions for the organisation the application is for, or have admin permissions for any organisation on the server (see [set organisation permissions for user](#SetOrganisationPermissionsForUser) and [permissions](#permissions)). You can approve the request with [approve](#approve) or reject the request with [reject](#reject). Both commands take the member to approve and the org for which the application is for as arguments.

Once you approve or reject an application the user will be sent a private message informing them about the state of their application. In the case of an approved application the user will also get the role corresponding to the organisation they joined. If this is the first organisation the user joins their server nickname will be updated to the name they provided in the application.

## Set organisation permissions for user

You can update the organisation permissions for a server member with the [permissions](#permissions)-command. The command recognises three levels of permissions: user, moderator, and admin. User is the base permissions level and has no special rights. Moderators can approve and reject applications. Admins can [approve and reject applications](#ApprovingOrRejectingAMemberApplication), [add organisations](#AddingOrganisations), [manually add or remove users from organisations](#ManuallyAddingAndRemovingUsersFromOrganisations) and update user permissions for any organisation. It goes without saying you should only give the admin permission to people you really trust.

The command takes the member whose permissions should be updated, the organisation the permissions are for and the new permission level as arguments. The command is only usable by users with discord server administrator rights or those who have admin-level permissions for any organisation on the server.

## Manually adding and removing users from organisations

Users who have discord server administrator rights or admin level permissions for any bot organisation can manually add and remove other users from organisations. This is done with the [add-to-org](#add-to-org) and [remove-from-org](#remove-from-org) commands. Both commands take the member who is being targeted and the organisation to/from which the move will happen as arguments.

# Commands

This part of the guide contains all the commands of the bot with explanations and short usage descriptions in alphabetical order. Each section begins with the usage explanation. Mandatory arguments are marked by surrounding them in <>-signs while optional arguments (currently none) will be marked by surrounding them in []-signs.

## add-org

`/add-org <organisation name>`

Add an organisation to the server. Creates a role and a category channel for the org. The organisation name can consist of multiple words and doesn't need to be surrounded in quotes. Attempting to use special characters in organisation name will result in a crash. Validation and sophisticated error message for this TBA. Usable only by users with discord server administrator rights or admin level permissions to any organisation created by the bot (see [permissions](#permissions)).

## add-to-org

`/add-to-org <member> <org>`

Add the specified member to the specified org. Usable only by users with discord server administrator rights or admin level permissions to any organisation created by the bot (see [permissions](#permissions)).

## approve

`/approve <member> <org>`

Approve the application of the specified member to join the specified org. Usable by users with moderator level permissions to the org to join, admin level permissions to any org or discord servers administrator rights (see [permissions](#permissions)).

## join

`/join <org>`

Creates an application to join the given org

## permissions

`/permissions <member> <org> <permission-level>`

Update the permission level of the specified member in the specified org. Supported permission levels are 'user', 'moderator' and 'admin'. Usable by users with moderator level permissions to the org to join, admin level permissions to any org or discord servers administrator rights (see [permissions](#permissions)). See [set organisation permissions for user](#SetOrganisationPermissionsForUser) for explanation of the different levels.

## register-admin-channel

`/register-admin-channel`

Sets this channel as the administrator channel of the bot. Usable only by users with discord server administrator rights.

## reject

`/reject<member> <org>`

Reject the application of the specified member to join the specified org. Usable by users with moderator level permissions to the org to join, admin level permissions to any org or discord servers administrator rights (see [permissions](#permissions)).

## remove-from-org

`/remove-from-org <member> <org>`

Remove the specified member from the specified org. Usable only by users with discord server administrator rights or admin level permissions to any organisation created by the bot (see [permissions](#permissions)).