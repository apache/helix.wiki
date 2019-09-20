## Background
The intention of this guide is to provide steps to setup code style in IntelliJ IDE for Helix.

## Configure Code Style in IntelliJ for Helix Development
### Configure a new copyright profile
1. In the Settings/Preferences dialog (⌃⌥S) (For Mac users, use command-comma ⌘,), select **Editor | Copyright | Copyright Profiles**.
2. Click **+** and name the new profile.
3. Enter below Apache License as copyright notice text.
```
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
```
click **Validate** to make sure that it is configured correctly.

![](https://user-images.githubusercontent.com/5187721/65347952-ed09dc80-db94-11e9-8e90-36c2adc9ad17.png)

### Configure copyright text format
1. In the Settings/Preferences dialog (⌃⌥S) (For Mac users, use command-comma ⌘,), select **Editor | Copyright | Formatting | Java**.
2. In **Location in File**, check **Before Imports**

![](https://user-images.githubusercontent.com/5187721/65348372-d748e700-db95-11e9-9c78-9c2760752bad.png) 
 
### Import code style schema
1. **File | Settings | Editor | Code Style**
2. Select the small gear icon next to **Scheme**, select **Import Scheme | IntelliJ IDEA code style XML**
3. Select the file **helix-style-intellij.xml**
4. Select **OK | Apply | OK**
Ensure the **Helix Style** Scheme is selected.

![](https://user-images.githubusercontent.com/5187721/65349962-80dda780-db99-11e9-8b6d-b4d02c200130.png)

