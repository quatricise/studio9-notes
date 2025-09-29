# Prerequisites and Limited Warranty

I set this up on a Windown 10 machine. I don't know if I can make guarantees about it working on any other kind of machine.

%% @todo decide whether I am actually writing this, and if so, think about adding these ideas into the Notion by Jeroným Holer. There is already so much there it would be stupid to completely rewrite this, unless it was to be my life's legacy. %%

# Requirements 3rd-party

%% @todo insert download links everywhere you can %%

## .NET runtime environment 9.0+
(install via Visual Studio Installer)

## Windows IIS
@todo list all the Windows Functions that must be enabled for this to work

The IIS user IUSR must have complete access to your `D:/internet/` folder, historically most parts of the entire wM ecosystem are setup so that they point to this folder. If you can, save your web projects into there.
## SQL Server Management Studio 
(v2022 works)

## SQL Server
(v2022    @todo I think)

## ISAPI Rewrite 3

## HELICON 
(@todo i think this might be part of ISAPI or the other way around)

# Requirements: Internal tools

**Website setup files:** 
`create_all_dir_[projectname].vbs` this is what the VB (Visual Basic) script is named like that creates a lot of the applications and directories for each website.

%% @todo the remaining info about how to setup a new site is in the Notion tutorial %%

**Database insertion tools**
When setting up a new website, you ideally want to have its database records available. Somebody else must do this for you and they will generate you an SQL file that inputs their data, for this specific website, into your version of the locally working database.

The files look something like `Inserts_20250926093135.sql`. They are created by an internal tool called *DataInsertionGenerator.exe*. 

When running the sql file — **backup your B2W_CMS database** — the tool isn't perfect and may screw something up. Don't ask what that is, I don't know, just backup.

# Folder structuring

@todo ahaa this is the big one, the big fish, this needs to be explained rather well.