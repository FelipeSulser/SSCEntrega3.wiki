#Error 1
SSCEntrega3-ejb.dist-ear:
/home/haritz/NetBeansProjects/SSCEntrega3/nbproject/build-impl.xml:208: The following error occurred while executing this line:
/home/haritz/NetBeansProjects/SSCEntrega3/SSCEntrega3-war/nbproject/build-impl.xml:797: The libs.CopyLibs.classpath property is not set up.
This property must point to 
org-netbeans-modules-java-j2seproject-copylibstask.jar file which is part
of NetBeans IDE installation and is usually located at 
<netbeans_installation>/java<version>/ant/extra folder.
Either open the project in the IDE and make sure CopyLibs library
exists or setup the property manually. For example like this:
 ant -Dlibs.CopyLibs.classpath=a/path/to/org-netbeans-modules-java-j2seproject-copylibstask.jar

##Solución
http://www.luv2code.com/2012/06/07/how-to-fix-the-libs-copylibs-classpath-problem-in-netbeans-7/
