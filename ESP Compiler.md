Editing ESP files is really messy. 

They are big gnarly binary files. 

The two main tools that can be used to edit them manually (CreationKit and xEdit) are both pretty heavyweight in terms of their loading times and user interfaces.

In particular, it's pretty hard to:

- browse an esp file
- extract one or more parts
- insert one or more changes
- collaborate with others
- manage the files under source control

My proposal is to move away from ESP files as the things that we edit directly.

Instead we should have a textual "source" format, and a compiler/decompiler.

The compiler should be a command line tool, but also a DLL so that other tools can use it easily.

The source format should be text-based. A single ESP file should be represented as a _directory_. 

Each record in this should be represented as a text file (for simple records), or a subdirectory containing a text source file and additional binary resource files. Groups should be represented as subdirectories.

## Compilation

The compiler should be able to take the contents of a `.esps` (ESP source) folder, and turn it into an `.esp` file.

Initially this should be a fairly dumb mechanical process where every record and field has to be defined explicitly. Ordering of records in the output file should be determined by an alphabetical sort of the file names, so that it is deterministic. The files names themselves should be independent of the actual output, so that they can be semantically meaningful.

Eventually it could be made more sophisticated so that the compiler is able to error-check the contents, and/or synthesise parts of the file that can be automatically determined. For example possibly file could be automatically processed into editorIDs (although there may be reasons why that wouldn't be a good idea).

## Decompilation

The ultimate aim of this project would be to allow ESPs to be created from scratch in source format, but whilst the compiler is in its infancy this will be difficult. In addition there will always be ESPs out there that have been created in other ways, and tools which require the use of the binary format.

For these reasons, it will be essential to be able to _decompile_ an `.esp` file into an `.esps` folder.

Note that because ESP is an untagged binary format, producing a fully readable source folder will require complete knowledge of the structure. You can't turn an ARMO record into a text file with nice names for the various fields unless you know the tag for each of those fields and the binary structures that they represent.

However, there's an intermediate solution which is to support a raw "data blob" representation for records and fields. By default this can be used for any record or field that the decompiler has not been taught about. These items will just be ascii-encoded hex representing the bytes, allowing them to be "compiled" back perfectly, but making them pretty much impossible to edit. Over time, they will become a rarity as the compiler/decompiler is taught the structure.

## Tool Access

The compiler/decompiler should be made available as a DLL as well as a command line tool, to simplify use of it by tools.

The long-term objective here would be to remove the need for every tool to implement their own ESP reading/writing code. Tools can be moved over to working with the source format instead, and can call into the compiler/decompiler only when they are importing items or outputting final esps.
