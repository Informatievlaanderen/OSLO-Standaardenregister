This application profile describes an information model for an application whose use case is to send 
notifications from a Public Organization to individuals and organizations and wants to exchange information about them between 
various information systems. A notification is a message from a sender to a recipient, with the purpose of 
informing the recipient about a particular event or newsworthy. 
The intent to send a notification is expressed by the InformActionInAction class 
([schema:InformAction](https://schema.org/InformAction)) and can be described using properties that are listed under 
provide more information about the target audience, content, and relevance of the message. The target audience of an InformActionInitiative can 
are determined based on a target audience type — whose content is application-specific, for example all users 
of a specific application —, a geographic area, or an identifier. 
The translation of this target audience into a set of recipients (with an email address or phone number for each recipient) 
falls outside the scope of this application profile and must be developed within a specific application.