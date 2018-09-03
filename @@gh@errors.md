# List of Errors


# `AB` -- _runt/libs/tool-manifest-writer_

 * ***`AB01`***:  Failed to build the immutable manifest from the mutable one. \<MutableJavaManifest.java>
 * ***`AB02`***:  The specified value is of the wrong class type. \<MutableJavaManifest.java>

# `AC` -- _runt/libs/collections_

 * ***`AC01`***:  There was at least one exception which occurred while closing the list. \<CloseableList.java>
   * The number of exceptions thrown
 * ***`AC02`***:  The empty iterator contains no elements. \<EmptyIterator.java>
 * ***`AC03`***:  Cannot remove elements from the empty iterator. \<EmptyIterator.java>
 * ***`AC04`***:  The empty list contains no elements. \<EmptyList.java>
 * ***`AC05`***:  The sub-deque limit is zero or negative. \<MultiSetDeque.java>
 * ***`AC06`***:  No more elements to iterate over. \<\_\_MapIterator\_\_.java>
 * ***`AC07`***:  No last entry exists for deletion. \<\_\_MapIterator\_\_.java>
 * ***`AC08`***:  Referenced node was deleted. \<\_\_MapIterator\_\_.java>
 * ***`AC09`***:  Deque capacity would be exceeded. \<\_\_Sub\_\_.java>
 * ***`AC0a`***:  The deque is empty. \<\_\_Sub\_\_.java>
 * ***`AC0b`***:  The deque is empty. \<\_\_Sub\_\_.java>

# `AD` -- _runt/apis/meep-midlet_

 * ***`AD01`***:  No MIDlet is currently active. \<ActiveMidlet.java>
 * ***`AD02`***:  Only a single MIDlet may be active at a time. \<ActiveMidlet.java>

# `AE` -- _runt/libs/byte-deque_

 * ***`AE01`***:  The block size of the data deque is not a power of two. \<ByteDeque.java>
   * The specified block size
 * ***`AE02`***:  Negative deque capacity specified. \<ByteDeque.java>
 * ***`AE03`***:  Adding bytes to the start would exceed the capacity of the queue. \<ByteDeque.java>
 * ***`AE04`***:  Adding bytes to the end would exceed the capacity of the queue. \<ByteDeque.java>
 * ***`AE05`***:  Attempt to delete starting from a negative address. \<ByteDeque.java>
 * ***`AE06`***:  Request get at a negative index. \<ByteDeque.java>
 * ***`AE07`***:  Could not get the byte at the given position because it exceeds the deque bounds. \<ByteDeque.java>
   * The index
 * ***`AE08`***:  Request get at a negative index. \<ByteDeque.java>
 * ***`AE09`***:  The requested address is outside of the bounds of the queue. \<ByteDeque.java>
   * The requested address
   * The number of bytes in the queue
 * ***`AE0a`***:  Could not get the first byte because the deque is empty. \<ByteDeque.java>
 * ***`AE0b`***:  Could not remove the last byte because the deque is empty. \<ByteDeque.java>
 * ***`AE0c`***:  Could not remove the first byte because the deque is empty. \<ByteDeque.java>
 * ***`AE0d`***:  Could not remove the last byte because the deque is empty. \<ByteDeque.java>
 * ***`AE0e`***:  Request set at a negative index. \<ByteDeque.java>
 * ***`AE0f`***:  Could not set the byte at the given position because it exceeds the deque bounds. \<ByteDeque.java>
   * The index
 * ***`AE0g`***:  Request set at a negative index. \<ByteDeque.java>
 * ***`AE0h`***:  The requested address is outside of the bounds of the queue. \<ByteDeque.java>
   * The requested address
   * The number of bytes in the queue

# `AF` -- _bldt/javase/libs/javase-runtime_

 * ***`AF01`***:  Could not find the enumeration constant by the specified name in the given class. \<UserSideCalls.java>
   * The class name
   * The enum type
 * ***`AF02`***:  The main method is not static. \<Main.java>
 * ***`AF03`***:  No manifest is available? \<Main.java>
 * ***`AF04`***:  No main class is available? \<Main.java>
 * ***`AF05`***:  Threw another exception while waiting for a request to happen. \<SwingDisplays.java>
 * ***`AF07`***:  The enumeration value index is out of bounds. \<UserSideCalls.java>
   * The enumeration
   * The index
 * ***`AF08`***:  No entry points were found. \<Main.java>
 * ***`AF09`***:  Cannot use the specified pixel format. \<ColorInfo.java>
   * The pixel format to use
 * ***`AF0a`***:  Unsupported pixel format. \<ColorInfo.java>
   * The pixel format to use
 * ***`AF0b`***:  Unsupported pixel format. \<ColorInfo.java>
   * The pixel format to use
 * ***`AF0c`***:  Do not know how to create the given collectable. \<SwingDisplays.java>
   * The collectable type

# `AH` -- _runt/mids/interpreter_

 * ***`AH01`***:  The process has been garbage collected. \<Instance.java>
 * ***`AH02`***:  The interpreter has been garbage collected. \<VMProcess.java>
 * ***`AH03`***:  The specified class does not exist. \<VMThread.java>
   * The name of the class
 * ***`AH04`***:  The interpreter has been garbage collected. \<VMThread.java>
 * ***`AH05`***:  The process has been garbage collected. \<VMThread.java>

# `AI` -- _jitt/libs/jit-base_

 * ***`AI01`***:  Starting processing of the specified JAR. \<PrintStreamProgressNotifier.java>
   * The name of the JAR
 * ***`AI02`***:  Finished processing the specified JAR. \<PrintStreamProgressNotifier.java>
   * The name of the JAR
   * The number of nanoseconds it took to process
   * The number of resources
   * The number of classes
 * ***`AI03`***:  Processing the specified class. \<PrintStreamProgressNotifier.java>
   * The name of the JAR
   * The name of the class
   * The number of classes which are being processed
 * ***`AI04`***:  Processing the specified resource. \<PrintStreamProgressNotifier.java>
   * The name of the JAR
   * The name of the resource
   * The number of resource which are being processed

# `AL` -- _jitt/libs/jit-config_

 * ***`AL01`***:  The specified key has no assigned value. \<JITConfig.java>
   * The key
 * ***`AL02`***:  The specified key is null. \<JITConfig.java>
   * The key

# `AP` -- _runt/klib/kernel_

 * ***`AP01`***:  Could not initialize the service definition. \<KernelService.java>
 * ***`AP02`***:  The service index is outside of bounds. \<KernelServices.java>
   * The service index
 * ***`AP03`***:  Unimplemented kernel function. \<KernelSystemDispatch.java>
   * The kernel function
 * ***`AP04`***:  The service specified by the given client class does not exist. \<KernelServices.java>
   * The client class

# `AQ` -- _runt/libs/tool-compiler_

 * ***`AQ01`***:  No input files. \<Compiler.java>
 * ***`AQ02`***:  The specified path does not exist. \<FileInput.java>
   * The path to the file
 * ***`AQ03`***:  Could not read from the specified path. \<FileInput.java>
   * The path to the file
 * ***`AQ04`***:  Could not list directory contents. \<FilePathSet.java>
 * ***`AQ05`***:  Failed to write the specified file to the output stream. \<ZipCompilerOutput.java>
   * The file name
 * ***`AQ06`***:  Cannot write a single byte after the output has been closed. \<ZipCompilerOutput.java>
 * ***`AQ07`***:  Cannot write multiple bytes after the output has been closed. \<ZipCompilerOutput.java>
 * ***`AQ08`***:  Failed to open the ZIP entry. \<ZipInput.java>
   * The name of the entry
 * ***`AQ09`***:  Could not close the source ZIP. \<ZipPathSet.java>
 * ***`AQ0a`***:  No such entry exists within the ZIP. \<ZipPathSet.java>
   * The name of the entry
 * ***`AQ0b`***:  Read error attempting to open the input entry. \<ZipPathSet.java>
   * The name of the entry
 * ***`AQ0c`***:  Unicode sequence truncated at end of file. \<LogicalReader.java>
 * ***`AQ0d`***:  Invalid unicode escape sequence. \<LogicalReader.java>
   * The line
   * The column
 * ***`AQ0e`***:  Unknown character while tokenizing the Java source code. \<Tokenizer.java>
   * The character
   * The line
   * The column
 * ***`AQ0f`***:  The specified keywords are reserved and not valid. \<Tokenizer.java>
   * The keyword
 * ***`AQ0g`***:  End of file reached while reading a multi-line comment. \<Tokenizer.java>
 * ***`AQ0h`***:  Could not close the merged path set. \<MergedPathSet.java>
 * ***`AQ0i`***:  Could not find the specified input in the merged path set. \<MergedPathSet.java>
   * The input
 * ***`AQ0j`***:  Could not find the specified input in the distinct path set. \<DistinctPathSet.java>
   * The input
 * ***`AQ0k`***:  Could not obtain the last modified time. \<FileInput.java>
 * ***`AQ0l`***:  The specified input does not exist in the path set filesystem. \<FilePathSet.java>
   * The name
   * The expected path
 * ***`AQ0n`***:  Failed to compile. \<CuteRunnable.java>
 * ***`AQ0o`***:  Cannot determine classname of file because it has an unknown suffix. \<CuteRunnable.java>
   * The file name
 * ***`AQ0p`***:  Could not locate the node for the given class name. \<CompilerState.java>
   * The class name
 * ***`AQ0r`***:  Could not locate the node for the given class name, the source file where the class should have been located did not actually contain the class. \<CompilerState.java>
   * The class name
 * ***`AQ0s`***:  Parsing input source file for classes to compile. \<SourcedClassNode.java>
 * ***`AQ0t`***:  Could not read the input source file. \<SourcedClassNode.java>
   * The input source file
 * ***`AQ0u`***:  An identifier character cannot follow a numerical literal. \<Tokenizer.java>
   * The next character
 * ***`AQ0v`***:  Number has multiple decimal points, only one is valid. \<Tokenizer.java>
 * ***`AQ0w`***:  Could not determine type of number literal is used for the given string. \<Tokenizer.java>
   * The token string
 * ***`AQ0x`***:  No numberal literals left to put the literal under as they have all been ruled out. \<Tokenizer.java>
   * The current string sequence
 * ***`AQ0y`***:  Invalid elipses, three dots were expected but only two were read. \<Tokenizer.java>
 * ***`AQ0z`***:  Could not determine the used operator for the given sequence. \<Tokenizer.java>
   * The sequence
 * ***`AQ10`***:  Could not decode an operator. \<Tokenizer.java>
 * ***`AQ11`***:  Could not determine the operator to decode. \<Tokenizer.java>
 * ***`AQ2t`***:  Failed to close the tokenizer. \<Tokenizer.java>
 * ***`AQ2u`***:  Could not read the next character. \<Tokenizer.java>
 * ***`AQ37`***:  Failed to compile. \<CuteRunnable.java>
   * An exception or error was suppressed
 * ***`AQ3c`***:  Cannot peek a token with a negative offset. \<BufferedTokenSource.java>
 * ***`AQ3d`***:  Could not close the token source. \<BufferedTokenSource.java>
 * ***`AQ3e`***:  Cannot reset a mark when there have been no marks which were made. \<BufferedTokenSource.java>
 * ***`AQ3f`***:  Expected end of file or semicolons after an annotated package statement, annotated packages are only valid in package-info.java. \<CompilationUnitSyntax.java>
 * ***`AQ3g`***:  Expected identifier while parsing qualified identifier. if \(token.type\() != TokenType.IDENTIFIER) throw new SyntaxParseException\(token, "AQ3g"); Start with initial base StringBuilder sb = new StringBuilder\(); sb.append\(token.characters\()); Try to keep reading identifiers for \(;;) { Parsing no more token = \_\_t.peek\(); if \(token.type\() != TokenType.SYMBOL\_DOT) break; Consume the dot \_\_t.next\(); {@squirreljme.error AQ3h Expected identifier to follow dot in qualified identifier. \<QualifiedIdentifierSyntax.java>
 * ***`AQ3i`***:  The specified identifier is not a valid binary name. \<QualifiedIdentifierSyntax.java>
   * The identifier
 * ***`AQ3j`***:  Expected semi-colon to follow the package statement. \<CompilationUnitSyntax.java>
 * ***`AQ3k`***:  Duplicate modifier. \<ModifiersSyntax.java>
   * The modifier
 * ***`AQ3l`***:  Duplicate modifier. \<ModifiersSyntax.java>
   * The modifier
 * ***`AQ3m`***:  Expected interface to follow at symbol for declaring an annotation type. \<ClassSyntax.java>
 * ***`AQ3n`***:  Unknown token while parsing class. \<ClassSyntax.java>
 * ***`AQ3p`***:  Expected "import" when parsing an import statement. \<ImportStatementSyntax.java>
 * ***`AQ3q`***:  Expected identifier at start of import statement. \<ImportStatementSyntax.java>
 * ***`AQ3r`***:  Expected identifier while parsing the import statement. \<ImportStatementSyntax.java>
 * ***`AQ3s`***:  Expected semicolon to follow the wildcard symbol in the import statement. \<ImportStatementSyntax.java>
 * ***`AQ3t`***:  Expected dot or semi-colon to follow the identifier in the import statement. \<ImportStatementSyntax.java>
 * ***`AQ3u`***:  Parsed import declaration is not a valid binary name. \<ImportStatementSyntax.java>
 * ***`AQ3v`***:  Expected identifier to name the class as. \<ClassSyntax.java>
 * ***`AQ3w`***:  This type of class cannot extend other classes. \<ClassSyntax.java>
 * ***`AQ3y`***:  This type of class cannot implement interfaces. \<ClassSyntax.java>
 * ***`AQ3z`***:  Expected opening brace at start of class. \<ClassSyntax.java>
 * ***`AQ40`***:  The specified token does not represent a member that is a class, field, or method. \<ClassSyntax.java>
 * ***`AQ41`***:  Expected identifier at start of constructor. \<ClassConstructorSyntax.java>
 * ***`AQ42`***:  Expected identifier to name the method. \<SimpleMethodSyntax.java>
 * ***`AQ43`***:  Expected opening parenthesis when parsing formal parameters. \<FormalParametersSyntax.java>
 * ***`AQ44`***:  Duplicate modifier while parsing formal parameter modifiers. \<ModifiersSyntax.java>
   * The modifier
 * ***`AQ45`***:  Expected identifier for the parameter name. \<FormalParametersSyntax.java>
 * ***`AQ46`***:  Expected closing parenthesis to follow variadic argument in formal parameter. \<FormalParametersSyntax.java>
 * ***`AQ47`***:  Expected closing bracket to follow opening bracket for array declaration. \<FormalParametersSyntax.java>
 * ***`AQ48`***:  Expected start of expression to start with a given symbol. \<UnparsedExpressions.java>
   * The expected symbol
 * ***`AQ49`***:  Illegal modifiers specified for class constructor. \<ClassConstructorSyntax.java>
   * The modifiers
 * ***`AQ4a`***:  Duplicated throw statement. \<ClassConstructorSyntax.java>
   * The throw statement which was duplicated
 * ***`AQ4b`***:  Invalid type. \<TypeSyntax.java>
 * ***`AQ4c`***:  Types cannot have negative dimensions. \<TypeSyntax.java>
 * ***`AQ4d`***:  Expected closing bracket to follow opening bracket when declaring type. \<TypeSyntax.java>
 * ***`AQ4e`***:  Cannot initialize type with a negative number of dimensions. \<TypeSyntax.java>
 * ***`AQ4f`***:  Illegal modifiers specified for formal parameter. \(The modifiers \<FormalParameterSyntax.java>
 * ***`AQ4g`***:  Expected semicolon to follow abstract or native method. \<SimpleMethodSyntax.java>
 * ***`AQ4h`***:  Mismatch between the method having code or not and it being abstract and/or native. \<SimpleMethodSyntax.java>
 * ***`AQ4i`***:  There may be only one or none specified for public, protected, or private. \<ModifiersSyntax.java>
   * The modifiers
 * ***`AQ4j`***:  Duplicated throw statement. \<SimpleMethodSyntax.java>
   * The throw statement which was duplicated
 * ***`AQ4k`***:  Illegal modifiers specified for simple method. \<SimpleMethodSyntax.java>
   * The modifiers
 * ***`AQ4l`***:  Illegal class modifiers specified with the the given class type. \<ClassSyntax.java>
   * The class type
   * The class modifiers
 * ***`AQ4m`***:  Duplicate extends specified. \<ClassSyntax.java>
   * The type
 * ***`AQ4n`***:  Duplicate implements specified. \<ClassSyntax.java>
   * The type
 * ***`AQ4o`***:  The specified class of the given type cannot extend the given types. \(The class type; The inherited types \<ClassSyntax.java>
 * ***`AQ4p`***:  The specified class of the given type cannot implement the given types. \(The class type; The inherited types \<ClassSyntax.java>
 * ***`AQ4q`***:  An interface cannot contain a member represented by the given type. \<ClassSyntax.java>
   * The class type
 * ***`AQ4r`***:  An annotation cannot contain a member represented by the given type. \<ClassSyntax.java>
   * The class type
 * ***`AQ4s`***:  An class or enum cannot contain a member represented by the given type. \<ClassSyntax.java>
   * The class type
 * ***`AQ4t`***:  Expected closing brace at end of class. \<ClassSyntax.java>
 * ***`AQ4u`***:  Only annotation are valid modifiers for packages. \<CompilationUnitSyntax.java>
 * ***`AQ4v`***:  Expected at symbol at start of annotation. \<AnnotationSyntax.java>
 * ***`AQ4w`***:  This token might not have been closed properly as the end of file was reached. \<UnparsedExpressions.java>
 * ***`AQ4x`***:  Expected comma or closing parenthesis at end of annotation expression. \<AnnotationSyntax.java>
 * ***`AQ4y`***:  Expected comma or closing brace after annotation value. \<AnnotationSyntax.java>
 * ***`AQ50`***:  This is not a valid primary expression. \<ExpressionSyntaxParsers.java>
 * ***`AQ51`***:  Expected identifier while parsing a primary expression. \<ExpressionSyntaxParsers.java>
 * ***`AQ52`***:  The source file does not exist. \<RuntimeInput.java>
 * ***`AQ53`***:  Could not parse the syntax for the source file because it failed to read or has invalid syntax. \<RuntimeInput.java>
 * ***`AQ54`***:  Cannot process source file which does not end in .java. \<RuntimeInput.java>
 * ***`AQ55`***:  Cannot parse the source file because it does not have a valid name. \<RuntimeInput.java>
 * ***`AQ56`***:  Source code file specified a package which does not match the package represented in the source code itself. \<RuntimeInput.java>
   * The package the source is in
   * The package the source code actually specified
 * ***`AQ57`***:  Source package-info files cannot specify any classes. \<RuntimeInput.java>
 * ***`AQ58`***:  Classes contained within a compilation unit cannot be static, protected, or private. \<CompilationUnitSyntax.java>
   * The modifiers
 * ***`AQ59`***:  Class file contains multiple public classes. \<RuntimeInput.java>
   * The first found public class
   * The second found public class
 * ***`AQ5a`***:  The name of the public class in the file does not match the expected name of the source file. \<RuntimeInput.java>
   * The public class name
 * ***`AQ5b`***:  Source file declares no classes. \<RuntimeInput.java>
 * ***`AQ5c`***:  Structure has no symbol. \<Structures.java>
 * ***`AQ5d`***:  A structure already exists with the given symbol. \<Structures.java>
   * The symbol
 * ***`AQ5e`***:  Class constructor name does not match the name of the class. \<ClassSyntax.java>
   * This class name
   * The constructor name
 * ***`AQ5f`***:  Duplicate type parameter identifier. \<TypeParameters.java>
   * The identifier
 * ***`AQ5g`***:  Duplicate parameter name. \<FormalParameters.java>
   * The name of the parameter
 * ***`AQ5h`***:  Duplicate modifier. \<StructureModifiers.java>
   * The modifier
 * ***`AQ5i`***:  Unsupported modifier type. \<StructureModifiers.java>
   * The type

# `AR` -- _build/squirreljme-ipc_

 * ***`AR01`***:  An illegal character was specified in the API name. \(The API name) if \(StringUtils.firstIndex\("0rn:;", \_\_n) >= 0) throw new InvalidSuiteException\(String.format\("AR01 %s", \_\_n)); this.string = \_\_n; \<APIName.java>
 * ***`AR02`***:  Expected two or three fields for the configuration. \<Configuration.java>
   * The input string
 * ***`AR03`***:  Expected two commas in the MIDlet field. \<EntryPoints.java>
 * ***`AR04`***:  Expected input standard string to contain three fields separated by semi-colon. \<Standard.java>
   * The input string
 * ***`AR05`***:  Name in standard string is empty. \<Standard.java>
   * The input string
 * ***`AR06`***:  Expected four semi-colons in the dependency field. \<SuiteDependency.java>
   * The input dependency
 * ***`AR07`***:  Expected two semi-colons in the dependency field. \<SuiteDependency.java>
   * The input dependency
 * ***`AR08`***:  Illegal dependency check. \<SuiteDependency.java>
   * The dependency type
   * The target class
 * ***`AR09`***:  Dependencies on LIBlets must have the name, vendor, and version set. \<SuiteDependency.java>
   * The type
   * The level
   * The name
   * The vendor
   * The version
 * ***`AR0a`***:  The specified string is not a valid dependency type. \<SuiteDependencyType.java>
   * The input string
 * ***`AR0b`***:  No suite name was specified. \<SuiteInfo.java>
 * ***`AR0c`***:  No suite vendor was specified. \<SuiteInfo.java>
 * ***`AR0d`***:  No suite version was specified. \<SuiteInfo.java>
 * ***`AR0e`***:  An illegal character was specified in the midlet suite name. \<SuiteName.java>
   * The midlet suite name
 * ***`AR0f`***:  Cannot have a zero or negative dependency index. \<SuiteType.java>
 * ***`AR0g`***:  Could not obtain the type of suite from the input manifest. \<SuiteType.java>
 * ***`AR0h`***:  An illegal character was specified in the midlet suite vendor. \<SuiteVendor.java>
   * The midlet suite vendor
 * ***`AR0i`***:  Input version number is out of range, only 0 through 99 are valid. \<SuiteVersion.java>
   * The major version
   * The minor version
   * The release version
 * ***`AR0j`***:  Too many version fields in the specified string. \<SuiteVersion.java>
   * The input string
 * ***`AR0k`***:  An illegal character is in the version string. \<SuiteVersion.java>
   * The input string
   * The illegal character
 * ***`AR0l`***:  The version range cannot be blank. \<SuiteVersionRange.java>
 * ***`AR0m`***:  Major only wildcard versions must be a single asterisk. \<SuiteVersionRange.java>
   * The input string
 * ***`AR0n`***:  The last dot in a wildcard must be before the asterisk. \<SuiteVersionRange.java>
   * The input string
 * ***`AR0o`***:  There are too many decimal points in the wildcard version string. \<SuiteVersionRange.java>
   * The input string

# `AT` -- _runt/libs/datagram-packets_

 * ***`AT01`***:  Cannot have an outside of field packet with an offset which is not zero. \<Packet.java>
 * ***`AT02`***:  Cannot read into a variable sized packet. \<Packet.java>
 * ***`AT03`***:  Cannot respond with a negative length packet. \<Packet.java>
 * ***`AT04`***:  Cannot read from a negative position or a negative length. \<Packet.java>
 * ***`AT05`***:  Read exceeds the packet bounds. \<Packet.java>
   * The position
   * The read length
   * The length of the packet
   * The end position
 * ***`AT06`***:  Cannot write at a negative position. \<Packet.java>
 * ***`AT07`***:  Cannot write negative length. \<Packet.java>
 * ***`AT08`***:  Write exceeds the packet bounds. \<Packet.java>
 * ***`AT09`***:  Direct input read packet length mismatch. \<Packet.java>
 * ***`AT0a`***:  The string length is too long to write to the packet. \<Packet.java>
 * ***`AT0b`***:  Invalid farm and/or crop size specified. \<PacketFarm.java>
   * The farm size
   * The crop size
 * ***`AT0c`***:  Cannot have a packet with a negative length. \<PacketFarm.java>
 * ***`AT0d`***:  The crop mask or allocation size is not a multiple of the crop size. \<PacketFarm.java>
 * ***`AT0h`***:  Throwable has no message. \<\_\_ThrowableUtil\_\_.java>
 * ***`AT0i`***:  Cannot have a response handler with a key lock count of zero, a negative value, or not a power of two. \<\_\_ResponseHandler\_\_.java>
   * The input value
 * ***`AT0j`***:  Could not close the input stream. \<DatagramInputStream.java>
 * ***`AT0k`***:  Could not close the output stream. \<DatagramOutputStream.java>
 * ***`AT0l`***:  Could not read the remote packet stream name. \<\_\_PacketStreamReader\_\_.java>

# `AU` -- _bldt/libs/builder-support_

 * ***`AU01`***:  Could not read the binary manifest. \<Binary.java>
 * ***`AU02`***:  Cannot get suite information for the binary because there is no source code. \<Binary.java>
 * ***`AU03`***:  Cannot get the ZIP for this binary because it is out of date. \<Binary.java>
   * The name of this binary
 * ***`AU04`***:  Cannot get the ZIP for this binary because it is out of date. \<Binary.java>
   * The name of this binary
 * ***`AU05`***:  Cannot compile the specified project because it has no source code. \<BinaryManager.java>
   * The name of the project
 * ***`AU06`***:  Compiling the given project. \<BinaryManager.java>
   * The project name
 * ***`AU07`***:  Could not compile the specified project. \<BinaryManager.java>
   * The project which failed to compile
 * ***`AU08`***:  The specified binary does not exist. \<BinaryManager.java>
   * The name of the binary
 * ***`AU09`***:  Cannot open the specified path as a project because it does not exist. \<BinaryManager.java>
   * The path to open as a binary
 * ***`AU0a`***:  Could not locate the binary which statifies the given dependency. \<BinaryManager.java>
   * The dependency to look for
 * ***`AU0b`***:  Expected at sign in squirreljme.project type dependency. \<BinaryManager.java>
   * This project
 * ***`AU0c`***:  Could not locate the project with the specified dependency. \<BinaryManager.java>
   * This project
   * The dependency
 * ***`AU0d`***:  Unknown project argument. Usage: [-s path] [-o path] [-r path] [-j path] [-b path]; -s: The project source path; -o: The base directory for binary output; -r: The binary path for the run-time; -j: The binary path for the jit-time; -t: The binary path for the tests; -b: The binary path for the build-time \<ProjectManager.java>
 * ***`AU0e`***:  No command given. \<BuilderFactory.java>
 * ***`AU0f`***:  Could not obtain the binary manager. \<ProjectManager.java>
 * ***`AU0g`***:  Unknown argument. Usage: build [-r] [-j] [-t] [-b] \(projects...); -r: Build for run-time; -j: Build for jit-time; -t: Build for tests; -b: Build for build-time; \<BuilderFactory.java>
   * The switch
 * ***`AU0h`***:  Unknown command specified. Usage: command \(command arguments...); Valid commands are: build, c, sdk, suite, task, wintercoat .\<BuilderFactory.java>
   * The switch
 * ***`AU0i`***:  The specified option argument requires a value set to it. \<BuilderFactory.java>
   * The option argument
 * ***`AU0j`***:  Could not approximate the binary suite information. \<Source.java>
   * The name of the project
 * ***`AU0k`***:  No such source project exists. \<SourceManager.java>
   * The name of the source project
 * ***`AU0l`***:  The project source name contains an invalid character. \<SourceName.java>
   * The specified character
 * ***`AU0m`***:  Expected command for suite operation. \<SuiteFactory.java>
 * ***`AU0n`***:  The "suite install" command requires a path to a JAR file to install. \<SuiteFactory.java>
 * ***`AU0o`***:  Read/write error installing suite. \<SuiteFactory.java>
 * ***`AU0p`***:  The specified suite command is not valid. Valid commands are: ls, list; install \(path); . \<SuiteFactory.java>
   * The command
 * ***`AU0q`***:  Expected command for task operation. \<TaskFactory.java>
 * ***`AU0r`***:  Unknown argument. Usage: launch [suite] \(class name). \<TaskFactory.java>
 * ***`AU0s`***:  Expected name of class to start as a system task. \<TaskFactory.java>
 * ***`AU0t`***:  The task exited with the given status. \<TaskFactory.java>
   * The status
 * ***`AU0u`***:  The specified task command is not valid. Valid commands are: ls, list, launch .\<TaskFactory.java>
   * The command
 * ***`AU0v`***:  Could not locate a suite with the given name. \<TaskFactory.java>
   * The input name
 * ***`AU0w`***:  The suite installation failed with the given error code. \<\_\_SuiteInstallWaiter\_\_.java>
   * The error code
 * ***`AU0x`***:  Could not initialize the SDK factory. \<BuilderFactory.java>
 * ***`AU0y`***:  Expected command for SDK operation. \<SDKFactory.java>
 * ***`AU0z`***:  The specified sdk command is not valid. Valid commands are: build, internal .\<SDKFactory.java>
   * The command
 * ***`AU10`***:  Expected command for WinterCoat operation. \<WinterCoatFactory.java>
 * ***`AU11`***:  The specified wintercoat command is not valid. Valid commands are: build .\<WinterCoatFactory.java>
   * The command
 * ***`AU12`***:  Could not obtain the binary manager for WinterCoat operations. \<BuilderFactory.java>
 * ***`AU13`***:  Could not generate the wintercoat ROM file. \<WinterCoatFactory.java>
 * ***`AU14`***:  Expected a path to which the target ROM will be stored. \<WinterCoatFactory.java>
 * ***`AU15`***:  Could not get entry list for library. \<BinaryLibrary.java>
 * ***`AU16`***:  Could not read the ZIP entry. \<BinaryLibrary.java>
 * ***`AU17`***:  Could not generate the virtual test source project. \<TestSource.java>
 * ***`AU18`***:  Could not read the source manifest. \<BasicSource.java>
 * ***`AU19`***:  Tried to load a project but it was determined to not be a valid project, ignoring. \<SourceManager.java>
   * The project name
   * The exception message
 * ***`AU20`***:  Could not parse file for tests. \<TestParser.java>
 * ***`AU20`***:  Parsing the specified file and looking for tests. \<TestSource.java>
   * The file name
 * ***`AU22`***:  Binary paths array count does not match the number of time spaces available. \<ProjectManager.java>

# `AV` -- _runt/klib/kernel-lib-client_

 * ***`AV01`***:  Failed to install the library. \<LibrariesClient.java>
   * Result code
 * ***`AV08`***:  Cannot initialize an error report with no error. \<LibraryInstallationReport.java>

# `AX` -- _bldt/mids/dump-zip_

 * ***`AX01`***:  Cannot read from a negative offset. \<FileChannelBlockAccessor.java>
 * ***`AX02`***:  Read past end of file. \<FileChannelBlockAccessor.java>
 * ***`AX03`***:  Cannot read from a negative offset. \<FileChannelBlockAccessor.java>
 * ***`AX04`***:  Failed to properly read the specified file. \<Main.java>
   * The file name
   * The last entry read

# `AZ` -- _bldt/mids/uudecode_

 * ***`AZ01`***:  Unknown command line switch. \<Main.java>
   * The switch

# `BB` -- _runt/libs/tool-manifest-reader_

 * ***`BB01`***:  The specified character is not a valid key character. \<JavaManifest.java>
   * The character
   * The character code
 * ***`BB02`***:  Expected a space to follow the colon following the start of the key. \<JavaManifest.java>
 * ***`BB03`***:  Unknown manifest parse stage. \<JavaManifest.java>
   * The stage identifier
 * ***`BB04`***:  End of file reached while reading a partial key value. \<JavaManifest.java>

# `BC` -- _runt/klib/kernel-lib-server_

 * ***`BC02`***:  Cannot install applications which are SquirrelJME APIs, they must be pre-installed by the system. \<LibrariesDefinition.java>
 * ***`BC03`***:  The library to be installed is a duplicate. \<LibrariesDefinition.java>
 * ***`BC04`***:  The library with the specified index has already been registered. \<LibrariesDefinition.java>
   * The library index
 * ***`BC05`***:  Installing library which has an older version. \<LibrariesDefinition.java>
 * ***`BC06`***:  Installing library which has a newer version. \<LibrariesDefinition.java>
 * ***`BC07`***:  The library has already been installed. \<LibrariesDefinition.java>
 * ***`BC08`***:  No message specified in the throwable. \<LibrariesDefinition.java>
 * ***`BC09`***:  Unknown function. \<LibrariesServer.java>
   * The function
 * ***`BC0a`***:  The task is not permitted to install new applications. \<LibrariesServer.java>
 * ***`BC0b`***:  Cannot install the given application because a dependency it requires is missing. \<LibrariesDefinition.java>
   * The application attempted to be installed
   * The missing dependencies

# `BD` -- _runt/libs/io_

 * ***`BD01`***:  End of file reached. \<ExtendedDataInputStream.java>
 * ***`BD02`***:  The stream has not been marked. \<ExtendedDataInputStream.java>
 * ***`BD03`***:  Exceeded the number of bytes specified by mark. \<ExtendedDataInputStream.java>
 * ***`BD04`***:  Unhandled endianess. \<ExtendedDataOutputStream.java>
   * The endianess
 * ***`BD05`***:  Cannot align to zero or a negative amount. \<ExtendedDataOutputStream.java>
 * ***`BD06`***:  Byte value out of range. \<ExtendedDataOutputStream.java>
 * ***`BD07`***:  Short value out of range. \<ExtendedDataOutputStream.java>
 * ***`BD08`***:  Unsigned byte value out of range. \<ExtendedDataOutputStream.java>
 * ***`BD09`***:  Unsigned short value out of range. \<ExtendedDataOutputStream.java>
 * ***`BD0a`***:  The underlying stream has entered the error state. \<PrintStreamWriter.java>
 * ***`BD0b`***:  The limit is negative. \<SizeLimitedInputStream.java>
   * The negative limit
 * ***`BD0c`***:  Reached EOF on wrapped stream when requesting an exact number of bytes. \<SizeLimitedInputStream.java>
   * The current read count
   * The read limit
 * ***`BD0d`***:  Required an exact number of bytes however the limit was not yet reached, the input stream is too short. \<SizeLimitedInputStream.java>
   * The limit
   * The current position
 * ***`BD0e`***:  Required an exact number of bytes however the limit was not yet reached, the file is too short. \<SizeLimitedInputStream.java>
   * The limit
   * The current position
 * ***`BD0f`***:  Required an exact number of bytes however the limit was not yet reached. \<SizeLimitedInputStream.java>
   * The limit
   * The current position
 * ***`BD0g`***:  Expected padding character to follow for the last remaining bytes. \<Base64Decoder.java>
   * The expected character
   * The read character
 * ***`BD0h`***:  Reached EOF trying to read the MIME file header. \<MIMEFileDecoder.java>
 * ***`BD0i`***:  First line of file does not start with "begin-base64 ". \<MIMEFileDecoder.java>
 * ***`BD0j`***:  Could not parse the mode. catch \(NumberFormatException e) { throw new IOException\("BD0j", e); \<MIMEFileDecoder.java>
 * ***`BD0k`***:  End of the mime file data must end with four equal signs on a single line. if \(!end.equals\("====")) throw new IOException\("BD0k"); this.\_readeof = true; \<MIMEFileDecoder.java>
 * ***`BD0l`***:  Cannot set the indentation level to a negative value. \<IndentedOutputStream.java>

# `BE` -- _runt/mids/squirrel-quarrel_

 * ***`BE01`***:  Invalid player index. \<Players.java>
   * The index
 * ***`BE02`***:  Floating point operations not supported. \<GameRandom.java>
 * ***`BE03`***:  Megatile not in level range. \<World.java>
 * ***`BE04`***:  Cannot get terrain because the tile is out of range. \<MegaTile.java>
 * ***`BE06`***:  Player index out of range. \<PlayerColor.java>
   * The player index
 * ***`BE07`***:  Could not get the tile image for the given terrain. \<TerrainType.java>
   * The terrain type
 * ***`BE08`***:  Cannot morph a linked unit. \<Unit.java>
 * ***`BE0e`***:  Unknown unit size. \<BaseUnitInfo.java>
   * Unit size
 * ***`BE0i`***:  Failed to read the image data for the specified file. \<MegaTileCacher.java>
   * The terrain type
 * ***`BE0j`***:  The viewport cannot have a negative size. \<Viewport.java>
 * ***`BE0k`***:  Cannot set the viewport size to be zero or negative. \<Viewport.java>
 * ***`BE0l`***:  Failed to rea/write something. \<MainMidlet.java>
 * ***`BE0m`***:  Could not read integer from the input. \<ReplayInputStream.java>
 * ***`BE0n`***:  Could not read long from the input. \<ReplayInputStream.java>
 * ***`BE0o`***:  Could not write the integer value. \<ReplayOutputStream.java>
   * The value to write
 * ***`BE0p`***:  Could not write the long value. \<ReplayOutputStream.java>
   * The value to write
 * ***`BE0q`***:  Invalid initial settings magic number. \<InitialSettings.java>
   * The read magic number
 * ***`BE0r`***:  Could not read byte from the input. \<ReplayInputStream.java>
 * ***`BE0s`***:  Could not write the byte value. \<ReplayOutputStream.java>
   * The value to write
 * ***`BE0t`***:  The game screen which was requested is outside of the player bounds. \<SplitScreen.java>

# `BF` -- _runt/libs/zip_

 * ***`BF01`***:  Byte index is not within bounds. \<IBM437CodePage.java>
   * The byte
 * ***`BF02`***:  Decompressing using the given method is not supported. \<ZipCompressionType.java>
   * The current compression method
 * ***`BF03`***:  Compressing using the given compression algorithm is not supported. \<ZipCompressionType.java>
   * The compression algorithm
 * ***`BF04`***:  Cannot read from a negative offset. \<ArrayBlockAccessor.java>
 * ***`BF05`***:  Read past end of the block. \<ArrayBlockAccessor.java>
 * ***`BF06`***:  Cannot read from a negative offset. \<ArrayBlockAccessor.java>
 * ***`BF07`***:  Cannot read from a negative offset. \<FileChannelBlockAccessor.java>
 * ***`BF08`***:  Read past end of file. \<FileChannelBlockAccessor.java>
 * ***`BF09`***:  Cannot read from a negative offset. \<FileChannelBlockAccessor.java>
 * ***`BF0a`***:  Cannot open the entry because it is a directory. \<ZipBlockEntry.java>
   * The name of the entry
 * ***`BF0b`***:  Could not read the central directory data. \<ZipBlockEntry.java>
 * ***`BF0c`***:  Cannot open the entry because it uses too new of a version. \<ZipBlockEntry.java>
   * The version number
 * ***`BF0d`***:  Could not read the local file header from the ZIP file. \<ZipBlockEntry.java>
 * ***`BF0e`***:  The magic number for the local file header is not valid. \<ZipBlockEntry.java>
 * ***`BF0f`***:  Unknown compression method for entry. \<ZipBlockEntry.java>
   * The method identifier
 * ***`BF0g`***:  Could not read the name of the entry. \<ZipBlockEntry.java>
 * ***`BF0h`***:  Could not read the central directory data. \<ZipBlockEntry.java>
 * ***`BF0i`***:  Could not read the file name. \<ZipBlockEntry.java>
 * ***`BF0j`***:  The central directory is larger than the ZIP file, the ZIP is truncated. \<ZipBlockReader.java>
   * The central directory size
   * The size of the ZIP file
 * ***`BF0k`***:  The base address of the ZIP file exceeds the bound of the ZIP file. \<ZipBlockReader.java>
   * The central directory size
   * The size of the ZIP file
 * ***`BF0l`***:  Could not find the entry with the specified name. \<ZipBlockReader.java>
   * The name of the entry
 * ***`BF0m`***:  The specified entry does not exist within the ZIP file. \<ZipBlockReader.java>
   * The entry name
 * ***`BF0n`***:  Central directory extends past the end of the file. \<ZipBlockReader.java>
   * The current entry
   * The current read position
   * The size of the file
 * ***`BF0o`***:  The entry does not have a valid magic number. \<ZipBlockReader.java>
   * The entry index
 * ***`BF0p`***:  The file is too small to be a ZIP file. \<ZipBlockReader.java>
   * The size of file
 * ***`BF0q`***:  Could not find the end of the central directory in the ZIP file. \<ZipBlockReader.java>
 * ***`BF0r`***:  The start position and length cannot be negative. \<\_\_BlockAccessorRegionInputStream\_\_.java>
 * ***`BF0s`***:  CRC mismatch. \(The expected CRC; The calculated CRC; The number of read bytes \<\_\_CRCInputStream\_\_.java>
 * ***`BF0t`***:  CRC mismatch. \(The expected CRC; The calculated CRC; The number of read bytes \<\_\_CRCInputStream\_\_.java>
 * ***`BF0u`***:  Reached end of file in the entry however the size it consumes and/or its CRC does not match the expected values. \<ZipStreamEntry.java>
   * The expected CRC
   * The actual CRC
   * The expected uncompressed size
   * The actual uncompressed size
   * The expected compressed size
   * The actual compressed size
 * ***`BF0v`***:  Could not find end of entry because the entry exceeds the bounds of the ZIP file. \<ZipStreamEntry.java>
   * The number of read bytes
 * ***`BF0w`***:  Reached end of file in the entry however the size it consumes and/or its CRC does not match the expected values. \<ZipStreamEntry.java>
   * The expected CRC
   * The actual CRC
   * The expected uncompressed size
   * The actual uncompressed size
   * The expected compressed size
   * The actual compressed size
 * ***`BF0x`***:  Could not find end of entry because the entry exceeds the bounds of the ZIP file. \<ZipStreamEntry.java>
   * The number of read bytes
 * ***`BF0y`***:  Reached end of file before the end of the ZIP entry could be found. \<ZipStreamEntry.java>
 * ***`BF0z`***:  An entry is currently being read, it must first be closed. \<ZipStreamReader.java>
 * ***`BF10`***:  Zip version not suppored. \<ZipStreamReader.java>
   * The version
 * ***`BF11`***:  Encrypted entries not supported. \<ZipStreamReader.java>
 * ***`BF12`***:  Compression method not supported. \<ZipStreamReader.java>
   * The method
 * ***`BF13`***:  Entry exceeds 2GiB in size. \<ZipStreamReader.java>
   * The compressed size
   * The uncompressed size
 * ***`BF14`***:  Close of an incorrect entry. \<ZipStreamReader.java>
 * ***`BF15`***:  Cannot close the ZIP writer because an entry is still being written. \<ZipStreamWriter.java>
 * ***`BF16`***:  Cannot write new entry because the ZIP has been closed. \<ZipStreamWriter.java>
 * ***`BF17`***:  Cannot create a new entry for output because the previous entry has not be closed. \<ZipStreamWriter.java>
 * ***`BF18`***:  A ZIP file cannot have more than 65536 entries. \<ZipStreamWriter.java>
 * ***`BF19`***:  The length of the input file exceeds 65535 UTF-8 characters. \<ZipStreamWriter.java>
   * The filename length
 * ***`BF1a`***:  Cannot close entry because a current one is not being used. \<ZipStreamWriter.java>
 * ***`BF1b`***:  Either one or both of the compressed or uncompressed file sizes exceeds 4GiB. \<ZipStreamWriter.java>
   * The uncompressed size
   * The compressed size
 * ***`BF1c`***:  Cannot write a single byte because the stream is closed. \<ZipStreamWriter.java>
 * ***`BF1d`***:  Cannot write a single byte because the ZIP entry would exceed 4GiB. \<ZipStreamWriter.java>
 * ***`BF1e`***:  Cannot write multiple bytes because the stream is closed. \<ZipStreamWriter.java>
 * ***`BF1f`***:  Cannot write multiple bytes because the ZIP entry would exceed 4GiB. \<ZipStreamWriter.java>
 * ***`BF1g`***:  A negative number of bytes cannot be grabbed. \<DynamicHistoryInputStream.java>
   * The number of bytes to grab
 * ***`BF1h`***:  Cannot grab bytes because the stream is closed. \<DynamicHistoryInputStream.java>
 * ***`BF1i`***:  Cannot a peek byte which have already been read. \<DynamicHistoryInputStream.java>
   * The requested index
 * ***`BF1j`***:  Cannot peek a single byte because the stream is closed. \<DynamicHistoryInputStream.java>
 * ***`BF1k`***:  Cannot peek bytes which have already been read. \<DynamicHistoryInputStream.java>
   * The requested index
 * ***`BF1l`***:  Cannot peek multiple bytes because the stream is closed. \<DynamicHistoryInputStream.java>
 * ***`BF1m`***:  Cannot read a single byte because the stream has been closed. \<DynamicHistoryInputStream.java>
 * ***`BF1n`***:  The huffman tree was modified in the middle of iteration. \<HuffmanTreeInt.java>
 * ***`BF1o`***:  The symbol exceeds the range of the mask. \<HuffmanTreeInt.java>
   * The value
   * The mask
 * ***`BF1p`***:  The mask has a zero gap between bits or at the least significant end. \<HuffmanTreeInt.java>
   * The value
   * The mask
 * ***`BF1q`***:  Key not found in tree. \<HuffmanTreeInt.java>
 * ***`BF1r`***:  Unknown type or the error type was reached. \<InflaterInputStream.java>
   * The type code used in the stream
 * ***`BF1s`***:  Illegal dynamic huffman code. \<InflaterInputStream.java>
   * The code.
 * ***`BF1t`***:  The compressed stream is damaged by being too short or having an illegal tree access. \<InflaterInputStream.java>
 * ***`BF1u`***:  There may only be at most 19 used code lengths. \<InflaterInputStream.java>
   * The number of code lengths
 * ***`BF1v`***:  Illegal fixed huffman code. \<InflaterInputStream.java>
   * The code.
 * ***`BF1w`***:  Value mismatch reading the number of uncompressed symbols that exist. \<InflaterInputStream.java>
   * The length
   * The complement
   * The complemented input length
   * The complemented input complement
 * ***`BF1x`***:  Window access out of range. \<InflaterInputStream.java>
   * The distance
   * The length
 * ***`BF1y`***:  Illegal fixed distance code. \<InflaterInputStream.java>
   * The distance code
 * ***`BF1z`***:  Illegal length code. \<InflaterInputStream.java>
   * The length code
 * ***`BF20`***:  Reached EOF while reading bytes to decompress. \<InflaterInputStream.java>
   * Bits in the queue
   * Requested number of bits
 * ***`BF21`***:  A repeat code was specified, however this is the first entry. \<InflaterInputStream.java>
   * The last length index
 * ***`BF22`***:  Illegal code. \<InflaterInputStream.java>
   * The code
 * ***`BF23`***:  Out of bounds index read. \<InflaterInputStream.java>
 * ***`BF24`***:  Zero or negative window size specified. \<SlidingByteWindow.java>
   * The window size
 * ***`BF25`***:  Bulk read of window bytes would exceed the bounds of the window. \<SlidingByteWindow.java>
   * The bytes in the past to start the copy from
   * The number of bytes to read
   * The total number of bytes in the window
 * ***`BF26`***:  Get of a sliding window read did not read the expected number of bytes. \<SlidingByteWindow.java>
   * The expected number of bytes to read
   * The actual number read
 * ***`BF27`***:  The checksum for the ZLib stream is not valid. \<ZLibDecompressor.java>
   * The desired checksum
   * The actual checksum
 * ***`BF28`***:  Only deflate compressed ZLib streams are supported. \<ZLibDecompressor.java>
   * The compression method used
 * ***`BF29`***:  The specified binary logarithm specified for the sliding window is not valid. \<ZLibDecompressor.java>
   * The binary logarithm of the sliding window
 * ***`BF2a`***:  The checksum for the starting ZLib header is not a multiple of 31. \<ZLibDecompressor.java>
   * The checksum remainder
 * ***`BF2b`***:  Preset dictionaries in ZLib streams are not supported. \<ZLibDecompressor.java>

# `BG` -- _runt/klib/kernel-caller-base_

 * ***`BG01`***:  No such service for the given class exists. \<BaseCaller.java>
   * The class to provide a service for
 * ***`BG02`***:  Failed to initialize the factory for creating the client instance for a service. \<BaseCaller.java>
   * The requested service
 * ***`BG03`***:  Unknown packet. \<BaseCaller.java>
   * The packet

# `BH` -- _runt/klib/kernel-impl-base-file_

 * ***`BH01`***:  Could not read installed libraries. \<FileLibrariesProvider.java>
 * ***`BH02`***:  Could not read installed trusts. \<FileTrustProvider.java>
 * ***`BH03`***:  Failed to read the trust manifest. \<\_\_Utils\_\_.java>
 * ***`BH04`***:  Could not write the manifest. \<\_\_Utils\_\_.java>
 * ***`BH05`***:  Read/write error while writing library. \<FileLibrariesProvider.java>
 * ***`BH06`***:  The compiler did not return a library. \<FileLibrariesProvider.java>

# `BI` -- _runt/klib/kernel-trust-client_

 * ***`BI02`***:  The specified untrusted trust group is not valid. \<TrustClient.java>
   * The name
   * The vendor

# `BK` -- _bldt/mids/springcoat-vm_

 * ***`BK01`***:  No project to launch was specified. The format is project-name or project-name:entry-point-id. \<Main.java>
 * ***`BK02`***:  Could not locate the specified class. \<SpringClassLoader.java>
   * The class which was not found
   * The class file which was attempted to be located
 * ***`BK03`***:  Failed to read from the class path. \<SpringClassLoader.java>
 * ***`BK04`***:  The class is not formatted correctly. \<SpringClassLoader.java>
   * The class being read
 * ***`BK05`***:  Could not read from the source class file. \<SpringClassLoader.java>
   * The class being read

# `BM` -- _bldt/javase/libs/builder-implementation_

 * ***`BM01`***:  The system property used for the binary path was not specified. \<Main.java>
 * ***`BM01`***:  Unsupported Java version. \<HostCompiler.java>
 * ***`BM02`***:  Compilation failed. \<HostCompilerRunnable.java>
 * ***`BM02`***:  The system property used for the root of the SquirrelJME source tree was not specified. \<Main.java>
 * ***`BM03`***:  No system Java compiler exists. \<StandardCompiler.java>
 * ***`BM03`***:  The compiler has failed. \<HostCompilerRunnable.java>
 * ***`BM04`***:  Only class file output is supported. \<HostFileManager.java>
 * ***`BM04`***:  Only class file output is supported. \<\_\_FileManager\_\_.java>
 * ***`BM05`***:  Attempted to open input file as output. \<\_\_FileObject\_\_.java>
 * ***`BM05`***:  Do not know how to handle getting a file object from the given file name. \<HostFileManager.java>
   * The name of the file
 * ***`BM06`***:  Could not create a URI for the file. \<HostFileObject.java>
 * ***`BM06`***:  Could not create a URI for the file. \<\_\_FileObject\_\_.java>
 * ***`BM07`***:  Attempted to open input file as output. \<InputHostFileObject.java>
 * ***`BM07`***:  Do not know how to handle getting a file object from the given file name. \<\_\_FileManager\_\_.java>
   * The name of the file
 * ***`BM08`***:  Cannot open a writer for an input file. \<InputHostFileObject.java>
 * ***`BM08`***:  This file was opened for output. \<\_\_FileObject\_\_.java>
 * ***`BM09`***:  Cannot get character content for an output file. \<OutputHostFileObject.java>
 * ***`BM09`***:  Could not find the directory for the requested file. \<\_\_FileManager\_\_.java>
   * The requested file
 * ***`BM0a`***:  Cannot open an input stream for an output file. \<OutputHostFileObject.java>
 * ***`BM0b`***:  Cannot open a reader for an output file. \<OutputHostFileObject.java>
 * ***`BM0b`***:  Insufficient number of arguments. \<HostedLaunch.java>
 * ***`BM0c`***:  Failed to read the manifest. \<HostedLaunch.java>
 * ***`BM0d`***:  The JAR to launch does not specify any midlets and there is no main class. \<HostedLaunch.java>
 * ***`BM0e`***:  Expected two commas in the MIDlet field. \<EntryPoints.java>
 * ***`BM0f`***:  Failed to find the main class. \<HostedLaunch.java>
 * ***`BM0g`***:  Failed to launch the MIDlet. \<HostedLaunch.java>
 * ***`BM0i`***:  The requested entry point identifier is out of range. \<HostedLaunch.java>
   * The entry point identifier

# `BN` -- _jitt/libs/object-file_

 * ***`BN01`***:  A section by the specified name already exists. \<ObjectFile.java>
   * The section name

# `BP` -- _jitt/libs/jit-library_

 * ***`BP01`***:  Could not load the class data. \<Library.java>
 * ***`BP02`***:  No such class exists. \<Library.java>
   * The name of the requested class

# `DA` -- _runt/apis/meep-lui_

 * ***`DA01`***:  Initialization of color values out of range, they must be in the range of 0-255. \<DisplayColor.java>
   * Red
   * Green
   * Blue

# `DC` -- _runt/apis/meep-rms_

 * ***`DC01`***:  Could not get the name and/or vendor of the current MIDlet \<RecordClusterManager.java>
 * ***`DC02`***:  Could not initialize the file backed record cluster. \<FileRecordCluster.java>
   * The owner to initialize for
 * ***`DC03`***:  Could not list record store contents \<FileRecordCluster.java>
 * ***`DC04`***:  No record store manager exists. \<RecordStore.java>

# `DG` -- _runt/apis/meep-swm_

 * ***`DG01`***:  The current suite has been removed. \<Suite.java>
 * ***`DG02`***:  The given state flag cannot be set. \<Suite.java>
   * The state flag
 * ***`DG03`***:  Cannot change flags of the system suite. \<Suite.java>
 * ***`DG04`***:  Suite has no manifest file. \<Suite.java>
 * ***`DG05`***:  Could not read the suite manifest. \<Suite.java>
 * ***`DG06`***:  Task is in an invalid status state. \<Task.java>
   * The status
 * ***`DG07`***:  Failed to install the program due to the specified error. \<\_\_SuiteTracker\_\_.java>
   * The error code
   * The more detailed message associated with the error
 * ***`DG08`***:  The specified suite type cannot be listed. \<\_\_SystemSuiteManager\_\_.java>
   * The type
 * ***`DG09`***:  Cannot launch the specified program because it is of the system suite. \<\_\_SystemTaskManager\_\_.java>

# `EB` -- _runt/apis/midp-lcdui_

 * ***`EB02`***:  The specified constraint type is not valid. \<EditableText.java>
   * The type
 * ***`EB03`***:  The specified constraint flags are not valid. \<EditableText.java>
   * The constraint flags
 * ***`EB04`***:  The maximum characters in the text field cannot be zero or negative. \<EditableText.java>
   * The maximum characters
 * ***`EB05`***:  Cannot set the maximum size because the input text field would have an invalid value. \<EditableText.java>
 * ***`EB06`***:  Cannot set the specified string because it is not valid within the constraints. \<EditableText.java>
 * ***`EB07`***:  Cannot get the name for the given key code because it is not known. \<KeyNames.java>
   * The key code
 * ***`EB08`***:  Could not load the specified font family because it does not exist. \<FontManager.java>
   * The name of the family
 * ***`EB09`***:  Attempt to get the handle for a font which does not have a valid handle mapping. \<FontManager.java>
 * ***`EB0a`***:  Images cannot have the baseline anchor point. \<BasicGraphics.java>
 * ***`EB0b`***:  Images cannot have the baseline anchor point. \<BasicGraphics.java>
 * ***`EB0c`***:  Source rectangle from an image exceeds the bounds of the image. \<BasicGraphics.java>
 * ***`EB0d`***:  Color out of range. \<BasicGraphics.java>
   * Alpha
   * Red
   * Green
   * Blue
 * ***`EB0e`***:  Unknown blending mode. \<BasicGraphics.java>
 * ***`EB0f`***:  Cannot set the overlay blending mode because this graphics context does not have the alpha channel. \<BasicGraphics.java>
 * ***`EB0g`***:  Illegal stroke style. \<AbstractArrayGraphics.java>
 * ***`EB0g`***:  Illegal stroke style. \<BasicGraphics.java>
 * ***`EB0g`***:  Illegal stroke style. \<TemplateArrayGraphics.java>
 * ***`EB0h`***:  Invalid anchor point. \<BasicGraphics.java>
   * The anchor point
 * ***`EB0i`***:  Invalid anchor point. \<BasicGraphics.java>
   * The anchor point
 * ***`EB0j`***:  The specified class is not an array or is not a supported array for image data. \<PixelArrayGraphics.java>
   * The class
 * ***`EB0k`***:  The specified parameters exceed the bounds of the array. \<PixelArrayGraphics.java>
   * The pitch
   * The height
   * The offset
   * The pitch
   * The array length
   * The number of elements in the image
 * ***`EB0l`***:  Invalid width and/or height specified. \<PixelArrayGraphics.java>
 * ***`EB0m`***:  The pitch is less than the width. \<PixelArrayGraphics.java>
 * ***`EB0n`***:  Could not detect the image format used specified by the starting byte. \<ImageReaderDispatcher.java>
   * The starting byte
 * ***`EB0o`***:  Illegal PNG magic number. \<PNGReader.java>
 * ***`EB0p`***:  CRC mismatch in PNG data chunk. \<PNGReader.java>
   * Desired CRC
   * Actual CRC
   * Last chunk type read
 * ***`EB0q`***:  No image data has been loaded. \<PNGReader.java>
 * ***`EB0r`***:  Image has zero or negative width. \<PNGReader.java>
   * The width
 * ***`EB0s`***:  Image has zero or negative height. \<PNGReader.java>
   * The height
 * ***`EB0t`***:  Invalid PNG bit depth. \<PNGReader.java>
   * The bit depth
 * ***`EB0u`***:  Invalid PNG bit depth and color type combination. \<PNGReader.java>
   * The color type
   * The bit depth
 * ***`EB0v`***:  Only deflate compressed PNG images are supported. \<PNGReader.java>
   * The compression method
 * ***`EB0w`***:  Only adapative filtered PNGs are supported. \<PNGReader.java>
   * The filter type
 * ***`EB0x`***:  Unsupported PNG interlace method. \<PNGReader.java>
   * The interlace type
 * ***`EB0y`***:  Paletted PNG image has no palette. \<PNGReader.java>
 * ***`EB0z`***:  Index exceeds the size of a palette. \<PNGReader.java>
   * The index
   * The palette size
 * ***`EB10`***:  The specified index is not within the bounds of the string. \<StringIndexOutOfBoundsException.java>
   * The string index
 * ***`EB11`***:  The specified number of milliseconds is negative. \<Alert.java>
   * The number of milliseconds specified
 * ***`EB12`***:  The image array does not have the same length as the string array. \<ChoiceGroup.java>
 * ***`EB13`***:  Invalid choice type specified for a choice group. \<ChoiceGroup.java>
   * The choice type
 * ***`EB14`***:  A string element contains a null entry. \<ChoiceGroup.java>
 * ***`EB15`***:  Cannot insert choice at the specified index because it is not within bounds. \<ChoiceGroup.java>
   * The index to add at
 * ***`EB16`***:  And invalid command type was specified. \<Command.java>
   * The command type
 * ***`EB17`***:  The specified color is not valid. \<Display.java>
   * The color ID
 * ***`EB18`***:  Unknown activity mode specified. \<Display.java>
 * ***`EB19`***:  Cannot show another alert when the alert to show is cleared. \<Display.java>
 * ***`EB1a`***:  Cannot vibrate for a negative duration. \<Display.java>
 * ***`EB1b`***:  Cannot get the best image size of the specified element. \<Display.java>
   * The element specifier
 * ***`EB1e`***:  Could not get the display for the specified MIDlet because no displays are available. \<Display.java>
 * ***`EB1f`***:  No displays are available. \<Display.java>
 * ***`EB1g`***:  Invalid font face specified. \<Font.java>
   * The face
 * ***`EB1h`***:  Invalid font size specified. \<Font.java>
   * The size
 * ***`EB1i`***:  Invalid font style specified. \<Font.java>
   * The style
 * ***`EB1j`***:  Cannot get mutable graphic operations for an immutable image. \<Image.java>
 * ***`EB1k`***:  The source coordinates are negative. \<Image.java>
 * ***`EB1l`***:  The absolute value of the scanline length exceeds the read width. \<Image.java>
 * ***`EB1m`***:  Reading of RGB data would exceed the bounds out the output array. \<Image.java>
 * ***`EB1n`***:  The area to read exceeds the bounds of the image. \<Image.java>
 * ***`EB1o`***:  Could not load the image data. \<Image.java>
 * ***`EB1p`***:  Zero or negative image size requested. \<Image.java>
 * ***`EB1q`***:  The specified resource does not exist. \<Image.java>
   * The resource name
 * ***`EB1r`***:  Invalid image size. \<Image.java>
   * The width
   * The height
 * ***`EB1s`***:  The input integer buffer is shorter than the specified area. \<Image.java>
 * ***`EB1t`***:  Cannot set the label of an item which is contained within an Alert. \<Item.java>
 * ***`EB1v`***:  Cannot flush the graphics if the buffer is not preserved. \<GameCanvas.java>
 * ***`EB1w`***:  Could not map the given display because it is not a known display key. \<Display.java>
   * The display index
 * ***`EB1x`***:  Could not determine the type displayable that this is. \<\_\_Queue\_\_.java>
   * The displayable type
 * ***`EB1y`***:  The operation was interrupted. \<LcdServer.java>
 * ***`EB1z`***:  Execution has not yet finished. \<LcdRequest.java>
 * ***`EB20`***:  Unimplemented function. \<LcdRequest.java>
   * The function
 * ***`EB22`***:  The specified display index is not valid. \<LcdDisplays.java>
   * The display index
 * ***`EB23`***:  Unknown LCDUI callback function. \<\_\_LocalCallback\_\_.java>
   * The function
 * ***`EB25`***:  Could not set the alert and its exit displayable because it is already set on a display. \<Display.java>
 * ***`EB25`***:  The displayable to show on exit after showing an alert cannot be an alert. \<Display.java>
 * ***`EB27`***:  Could not set the displayable to be shown because it is already being shown on a display. \<Display.java>
 * ***`EB29`***:  Cannot create display heads. \<LcdServer.java>
 * ***`EB2c`***:  The listener was never added to the listener set. \<Display.java>
 * ***`EB2d`***:  Invalid width and/or height specified. \<AbstractArrayGraphics.java>
 * ***`EB2e`***:  The pitch is less than the width. \<AbstractArrayGraphics.java>
 * ***`EB2f`***:  The input palette does not have enough entries to store color information. \<AbstractIndexedArrayGraphics.java>
 * ***`EB2g`***:  The specified parameters exceed the bounds of the array. \<AbstractArrayGraphics.java>
   * The width
   * The height
   * The offset
   * The pitch
   * The array length
   * The number of elements in the image
 * ***`EB2h`***:  Color out of range. \<AbstractArrayGraphics.java>
   * Alpha
   * Red
   * Green
   * Blue
 * ***`EB2i`***:  Unknown blending mode. \<AbstractArrayGraphics.java>
 * ***`EB2j`***:  Cannot set the overlay blending mode because this graphics context does not have the alpha channel. \<AbstractArrayGraphics.java>
 * ***`EB2k`***:  Cannot set labels for spacers. \<Spacer.java>
 * ***`EB2l`***:  Cannot set the default command for spacers. \<Spacer.java>
 * ***`EB2m`***:  Cannot add commands for spacers. \<Spacer.java>
 * ***`EBT0`***:  Invalid width and/or height specified. \<TemplateArrayGraphics.java>
 * ***`EBT1`***:  The pitch is less than the width. \<TemplateArrayGraphics.java>
 * ***`EBT2`***:  The specified parameters exceed the bounds of the array. \<TemplateArrayGraphics.java>
   * The pitch
   * The height
   * The offset
   * The pitch
   * The array length
   * The number of elements in the image
 * ***`EBT4`***:  Color out of range. \<TemplateArrayGraphics.java>
   * Alpha
   * Red
   * Green
   * Blue
 * ***`EBT5`***:  Unknown blending mode. \<TemplateArrayGraphics.java>
 * ***`EBT6`***:  Cannot set the overlay blending mode because this graphics context does not have the alpha channel. \<TemplateArrayGraphics.java>
 * ***`EBT7`***:  The input palette does not have enough entries to store color information. \<TemplateArrayGraphics.java>

# `EC` -- _runt/apis/gcf_

 * ***`EC01`***:  The URI does not have a scheme. \<Connector.java>
   * The URI
 * ***`EC02`***:  Unhandled URI protocol. \<Connector.java>
   * The URI
 * ***`EC03`***:  The specified URI is not an input connection. \<Connector.java>
   * The URI
 * ***`EC04`***:  The specified URI is not an output connection. \<Connector.java>
   * The URI

# `EJ` -- _runt/apis/opengles_

 * ***`EJ01`***:  No display was specified for choosing a configuration. \<DefaultEGL.java>
 * ***`EJ02`***:  The array containing the number of configurations written has a length of zero. \<DefaultEGL.java>
 * ***`EJ03`***:  Requested more configurations than what may be output. \<DefaultEGL.java>
 * ***`EJ04`***:  The attribute list does not end with EGL\_NONE. \<DefaultEGL.java>
 * ***`EJ05`***:  No native display was specified when obtaining an OpenGL ES display. \<DefaultEGL.java>
 * ***`EJ06`***:  No display was specified. \<DefaultEGL.java>
 * ***`EJ07`***:  An output version was specified, however it has a length lower than two. \<DefaultEGL.java>
 * ***`EJ08`***:  Cannot query string a null display. \<DefaultEGL.java>
 * ***`EJ09`***:  Cannot get the GL instance of a null context. \<EGL10.java>
 * ***`EJ0a`***:  The specified class type cannot be used as a display for OpenGL ES graphics. \<DefaultDisplay.java>
   * The class type

# `JC` -- _runt/libs/tool-classfile_

 * ***`JC01`***:  The specified code length is not valid. \<ByteCode.java>
   * The code length
 * ***`JC02`***:  The operation exceeds the bounds of the method byte code. \<ByteCode.java>
   * The operation pointer
   * The operation length
   * The code length
 * ***`JC03`***:  Duplicate stack map tables exist within the method byte code. \<ByteCode.java>
 * ***`JC04`***:  Failed to read from the code attribute. \<ByteCode.java>
 * ***`JC05`***:  The instruction at the specified address is not valid. \<ByteCode.java>
   * The address
 * ***`JC06`***:  The instruction at the specified address is not valid. \<ByteCode.java>
   * The address
 * ***`JC07`***:  The method owning this byte code has been garbage collected. \<ByteCode.java>
 * ***`JC08`***:  The wide instruction cannot be the last instruction in a method. \<ByteCode.java>
   * The address
 * ***`JC09`***:  Unsupported instruction specified in the method byte code. \<ByteCode.java>
   * The operation
   * The address
 * ***`JC0a`***:  Invokedynamic is not supported in this virtual machine. \<ByteCode.java>
   * The address
 * ***`JC0b`***:  Cannot get the length of the specified operation because it is not valid. \<ByteCode.java>
   * The operation
   * The address
 * ***`JC0c`***:  Either Object has a superclass which it cannot extend any class or any other class does not have a super class. \<ClassFile.java>
   * The current class name
   * The super class name
 * ***`JC0d`***:  Cannot create a special class because it is not an array or primitive type. \<ClassFile.java>
   * The descriptor
 * ***`JC0e`***:  The magic number for the class is not valid. \<ClassFile.java>
   * The read magic number
   * The expected magic number
 * ***`JC0f`***:  The version number of the input class file is not valid. \<ClassFile.java>
   * The version number
 * ***`JC0g`***:  Expected end of the class to follow the attributes in the class. \<ClassFile.java>
   * The name of this class
 * ***`JC0h`***:  Attribute exceeds 2GiB in length. \<ClassFile.java>
   * The size of the attribute
 * ***`JC0i`***:  An interface must also be abstract. \<ClassFlags.java>
   * The class flags
 * ***`JC0j`***:  An interface cannot be final or enum and it must not have the special flag set. \<ClassFlags.java>
   * The class flags
 * ***`JC0k`***:  Annotations must be interfaces. \<ClassFlags.java>
   * The class flags
 * ***`JC0l`***:  A class cannot be both abstract and final. \<ClassFlags.java>
   * The class flags
 * ***`JC0m`***:  An address is negative. \<ExceptionHandler.java>
   * The start address
   * The end address
   * The handler address
 * ***`JC0n`***:  The end address is at or before the start address. \<ExceptionHandler.java>
   * The start address
   * The end address
 * ***`JC0o`***:  Address is outside of the bounds of the method. \<ExceptionHandlerTable.java>
   * The start address
   * The end address
   * The handler address
   * The code length
 * ***`JC0p`***:  A duplicate method exists within the class. \<Field.java>
   * The method name
   * The method descriptor
 * ***`JC0s`***:  The field descriptor cannot be blank. \<FieldDescriptor.java>
   * The field descriptor
 * ***`JC0t`***:  The field descriptor for a class must end with a semicolon. \<FieldDescriptor.java>
   * The field descriptor
 * ***`JC0u`***:  The field descriptor is not valid. \<FieldDescriptor.java>
   * The field descriptor
 * ***`JC0v`***:  A field cannot be both final and volatile. \<FieldFlags.java>
   * The field flags
 * ***`JC0w`***:  Flags for interface field has an incorrect set of flags. \<FieldFlags.java>
   * The field flags
 * ***`JC0x`***:  An undefined flag has been specified. \<Flags.java>
   * The extra bitfield flags
 * ***`JC0y`***:  The specified identifier contains an invalid character. \<Identifier.java>
   * The identifier
 * ***`JC0z`***:  Invocation of method did not have the matching interface/not-interface attribute. \<Instruction.java>
   * The operation
   * The address
   * The method reference
 * ***`JC10`***:  The operation at the specified address is not supported yet. \<Instruction.java>
   * The operation
   * The name of the operation
   * The address it is at
 * ***`JC11`***:  Illegal read off the end of the instruction array. \<Instruction.java>
   * The offset
   * The length of the code array
 * ***`JC12`***:  A duplicate method exists within the class. \<Method.java>
   * The method name
   * The method descriptor
 * ***`JC14`***:  The specified method does not have the correct matching for abstract and if code exists or not. \<Method.java>
   * The current class
   * The method name
   * The method type
   * The method flags
 * ***`JC15`***:  Method descriptors must start with an open parenthesis. \<MethodDescriptor.java>
   * The method descriptor
 * ***`JC16`***:  Reached end of descriptor parsing arguments. \<MethodDescriptor.java>
   * The method descriptor
 * ***`JC17`***:  Unknown field descriptor in method descriptor argument. \<MethodDescriptor.java>
   * The descriptor
 * ***`JC18`***:  The method descriptor has no return value. \<MethodDescriptor.java>
   * The method descriptor
 * ***`JC19`***:  An abstract method cannot be private, static, final, synchronized, native, or strictfp. \<MethodFlags.java>
   * The method flags
 * ***`JC1a`***:  Flags for interface method has an incorrect set of flags. \<MethodFlags.java>
   * The method flags
 * ***`JC1b`***:  Method names cannot contain less than or greater than signs. \<MethodName.java>
   * The method name
 * ***`JC1c`***:  The specified index is not within the bounds of the constant pool. \<Pool.java>
   * The index of the entry
 * ***`JC1d`***:  The specified entry's class is not of the expected class. \<Pool.java>
   * The index of the entry
   * The class the entry is
   * The expected class
 * ***`JC1e`***:  Expected the specified constant pool entry to not be the null entry. \<Pool.java>
   * The index
   * The expected class
 * ***`JC1f`***:  Modified UTF-8 data is not in the correct format. \<Pool.java>
 * ***`JC1g`***:  Java ME does not support dynamic invocation \(such as method handles or lambda expressions). \<Pool.java>
 * ***`JC1h`***:  Unknown tag type in the constant pool. \<Pool.java>
   * The constant pool tag
 * ***`JC1i`***:  The constant pool is not valid. \<Pool.java>
 * ***`JC1j`***:  The nothing type cannot be initialized. \<StackMapTableEntry.java>
   * The type
 * ***`JC1k`***:  Non-object types cannot be. uninitialized \<StackMapTableEntry.java>
   * The type
 * ***`JC1l`***:  The depth of the stack is not within the bounds of the stack. \<StackMapTableState.java>
   * The stack depth
   * The stack size
 * ***`JC1m`***:  The specified local variable is out of range. \<StackMapTableState.java>
   * The index
 * ***`JC1n`***:  The specified stack variable is out of range. \<StackMapTableState.java>
   * The index
 * ***`JC1o`***:  The type at the read index does not match the expected type following a wide type. \<StackMapTableState.java>
   * The wide type
   * The expected type
   * The actual type
 * ***`JC1p`***:  Long or double appears at the end of the type array and does not have a top associated with it. \<StackMapTableState.java>
 * ***`JC1q`***:  The arguments that are required for the given method exceeds the maximum number of permitted local variables. \<\_\_StackMapParser\_\_.java>
   * The method in question
   * The required number of local variables
   * The maximum number of local variables
 * ***`JC1r`***:  Unknown StackMapTable verification type. \<\_\_StackMapParser\_\_.java>
   * The verification type
 * ***`JC1s`***:  Failed to parse the stack map table. \<\_\_StackMapParser\_\_.java>
 * ***`JC1t`***:  Appending local variables to the frame however there is no room to place them. \<\_\_StackMapParser\_\_.java>
   * The remaining local count
 * ***`JC1u`***:  Could not chop off all local variables because there are no variables remaining to be chopped. \<\_\_StackMapParser\_\_.java>
   * The remaining variables to remove
 * ***`JC1v`***:  The number of specified local variables in the full frame exceeds the maximum permitted local variable count. \<\_\_StackMapParser\_\_.java>
   * The read local variable count
   * The number of locals the method uses
 * ***`JC1w`***:  The verification tag in the StackMap/StackMapTable attribute is not valid. \<\_\_StackMapParser\_\_.java>
   * The tag
 * ***`JC1x`***:  A duplicate stack map information for the specified address has already been loaded. \<\_\_StackMapParser\_\_.java>
   * The address
   * The already existing information
   * The information to be placed there
 * ***`JC1y`***:  Old-style full frame specified more local variables than there are in the method. \<\_\_StackMapParser\_\_.java>
   * The number of locals
   * The maximum number of locals
 * ***`JC1z`***:  Attributes with a size larger than two gigabytes are not supported. \<AttributeTable.java>
 * ***`JC20`***:  Duplicate annotation declared. \<AnnotationTable.java>
   * The declared annotation
 * ***`JC21`***:  The constant value is not compatible with the given field type. \<Field.java>
   * The value
   * The value type
   * The field type
 * ***`JC22`***:  Multiple access modifiers, inner classes can only be one or none of private, protected, or public. \<InnerClassFlags.java>
   * The flags
 * ***`JC23`***:  Inner class flags are not valid because they would produce invalid standard outer class flags. \<InnerClassFlags.java>
   * The flags
 * ***`JC24`***:  An anonymous inner class cannot have a declared outer class or name. \<InnerClasses.java>
   * The inner class
   * The outer class it is in
   * The name of the class
 * ***`JC25`***:  Invalid tag specified in annotation. \<Annotation.java>
   * The tag used
 * ***`JC26`***:  Annotation type is not correct. \<Annotation.java>
   * The type
 * ***`JC27`***:  Duplicate key within annotation. \<Annotation.java>
   * The key

# `NB` -- __

 * ***`NB01`***:  Illegal character used in project name. \<NewBootstrap.java>
   * The input project name
 * ***`NB02`***:  The specified project eventually depends on itself. \<NewBootstrap.java>
   * The project name
 * ***`NB03`***:  The entry point project does not exist. \<NewBootstrap.java>
 * ***`NB04`***:  Failed to compile the bootstrap due to a read/write error. \<NewBootstrap.java>
 * ***`NB06`***:  The dependency of a given project does not exist. \<NewBootstrap.java>
   * This project
   * The project it depends on
 * ***`NB07`***:  No Java compiler is available through the Java class library \(javax.tools.JavaCompiler), you may need to make sure that tools.jar is loaded into your classpath either manually \(although in most installations it should be automatic). \<NewBootstrap.java>
 * ***`NB08`***:  Compilation of this project failed. \<NewBootstrap.java>
   * The name of this project
 * ***`NB09`***:  Now compiling the specified project. \<NewBootstrap.java>
   * The name of the project being compiled
 * ***`NB0a`***:  Merging output JAR file. \<NewBootstrap.java>

# `ZZ` -- _runt/apis/cldc-compact_

 * ***`ZZ03`***:  Could not find the specified class. \<Class.java>
   * The name of the class
 * ***`ZZ04`***:  The default encoding is not supported by the virtual machine. \<String.java>
 * ***`ZZ05`***:  Cannot request a system property which has a blank key. \<System.java>
 * ***`ZZ06`***:  The sort range exceeds the array bounds. \<Arrays.java>
 * ***`ZZ07`***:  The from index exceeds the to index. \<Arrays.java>
 * ***`ZZ08`***:  Cannot get the first element because the linked list is empty. \<LinkedList.java>
 * ***`ZZ09`***:  Cannot get the last element because the linked list is empty. \<LinkedList.java>
 * ***`ZZ0a`***:  The initial capacity of the weak hash map is negative. \<WeakHashMap.java>
   * The negative initial capacity
 * ***`ZZ0b`***:  The load factor of the weak hash map is not positive. \<WeakHashMap.java>
   * The non-positive load factor
 * ***`ZZ0c`***:  No map to copy data from was specified. \<WeakHashMap.java>
 * ***`ZZ0e`***:  The empty string has no valid characters. \<EmptySequence.java>
 * ***`ZZ0g`***:  The system class cannot be initialized. \<System.java>
 * ***`ZZ0h`***:  No such service exists for the given class. \<ServiceAccessor.java>
   * The service class
 * ***`ZZ0i`***:  Could not initialize the service. \<ServiceAccessor.java>
   * The client class
 * ***`ZZ0j`***:  Cannot utilize the given class as an argument to a system call. \<SystemCall.java>
   * The class type
 * ***`ZZ0k`***:  Cannot pass the specified array type as a system call. \<SystemCall.java>
   * The class type
 * ***`ZZ0l`***:  An enumeration cannot have a negative ordinal. \<EnumType.java>
 * ***`ZZ0m`***:  Unimplemented local call. \<SystemCall.java>
   * The function
 * ***`ZZ0m`***:  Unknown local call. \<SystemCall.java>
   * The function
 * ***`ZZ0o`***:  Unimplemented remote call. \<SystemCall.java>
   * The function
 * ***`ZZ0p`***:  No such class exists. \<ClassType.java>
   * The given class
 * ***`ZZ0q`***:  The client provider did not return an instance of the client. \<ServiceAccessor.java>
   * The client class
 * ***`ZZ0r`***:  Cannot cast the enumeration to the given class because it does not match. \<EnumType.java>
   * The enumeration class
   * The passed class
 * ***`ZZ0s`***:  Cannot get the length of the given object because it is not an array. \<ArrayUtils.java>
   * The class type

# `cc` -- __

 * ***`cc.s`***: quirreljme.runtime.javase.lcdui.pixelformat=f This selects the format to use for the display when creating images. \<ColorInfo.java>
