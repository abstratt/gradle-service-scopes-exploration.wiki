![image](https://github.com/abstratt/gradle-service-scopes-exploration/assets/2187522/1efb245c-1d2a-4243-904d-68b2738ebaa0)


This was produced by running a patched Gradle version with these changes:

```
Index: platforms/core-runtime/base-services/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
diff --git a/platforms/core-runtime/base-services/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java b/platforms/core-runtime/base-services/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java
--- a/platforms/core-runtime/base-services/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java	(revision 6a0eee9e922845c50f5e5034d0f5e50e20c29912)
+++ b/platforms/core-runtime/base-services/src/main/java/org/gradle/internal/service/DefaultServiceRegistry.java	(date 1696549216880)
@@ -36,6 +36,7 @@
 import java.util.Formatter;
 import java.util.HashMap;
 import java.util.HashSet;
+import java.util.LinkedHashSet;
 import java.util.List;
 import java.util.Map;
 import java.util.Queue;
@@ -108,6 +109,8 @@
         this(null, parents);
     }
 
+    private static Set<String> stacks = Collections.synchronizedSet(new LinkedHashSet<String>());
+
     public DefaultServiceRegistry(String displayName, ServiceRegistry... parents) {
         this.displayName = displayName;
         this.ownServices = new OwnServices();
@@ -123,6 +126,29 @@
         this.thisAsServiceProvider = allServices;
 
         findProviderMethods(this);
+
+        System.out.println("/* dot */ " + this);
+        for (int i = 0; i < parents.length; i++) {
+            System.out.println("/* dot */ " + this + " -> " + parents[i]);
+        }
+//        StackTraceElement[] stack = new Throwable(toString()).getStackTrace();
+//        if (displayName != null || parents.length > 0) {
+//            StringWriter buffer = new StringWriter();
+//            PrintWriter writer = new PrintWriter(buffer);
+//            for (int i = 0, actual = 0; i < stack.length && actual < 10; i++) {
+//                if (stack[i].getClassName().startsWith("org.gradle")) {
+//                    writer.println("\t" + stack[i]);
+//                    actual++;
+//                }
+//            }
+//            writer.flush();
+//            String asString = buffer.toString();
+//            boolean first = stacks.add(asString);
+//            System.out.println(hierarchyString);
+//            if (first) {
+//                System.out.println(asString);
+//            }
+//        }
     }
 
     private static ServiceProvider setupParentServices(ServiceRegistry[] parents) {
@@ -163,7 +189,7 @@
     }
 
     private String getDisplayName() {
-        return displayName == null ? getClass().getSimpleName() : displayName;
+        return "\"" + (displayName == null ? getClass().getSimpleName() : displayName) + "@" + Integer.toHexString(System.identityHashCode(this)) + "\"";
     }
 
     @Override

```

This command line was used to produce the Graphviz file and open it:

```
{ echo "digraph { " ;  (/tmp/patched-gradle/bin/gradle | grep dot | cut -c 11-) ; echo "}"; } | dot -Tjpg -ooutput3.jpg ; open output3.jpg
```
 