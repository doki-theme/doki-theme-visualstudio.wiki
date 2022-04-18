Hide and Seek Master
---


# 1. Run Visual Studio In Debug Mode

# 2. Enable Select Element

![image](https://user-images.githubusercontent.com/15972415/163886864-8c5123a6-efd8-4f66-af9c-9576cc194c17.png)

# 3. Click Item to Inspect

![image](https://user-images.githubusercontent.com/15972415/163886921-1789a1b2-82c6-4661-97ca-e176f76eebf6.png)

# 4. Open Live Visual Tree in Visual Studio

![image](https://user-images.githubusercontent.com/15972415/163887000-61e7b346-c6fc-4ae2-89a8-c2f17b3a81bf.png)

# 5. Hover Over and find package specific information in tree

![image](https://user-images.githubusercontent.com/15972415/163887103-0749b9d8-85f7-4dc8-b40e-70a5ecbb70b0.png)

# 6. Find Package in VS installation

Mine is found here `C:\Program Files\Microsoft Visual Studio\2022\Community`

![image](https://user-images.githubusercontent.com/15972415/163887209-58e83581-9e27-4fcb-a35e-fb501c8c4fd4.png)

# 7. Inspect Resources.dll

The xaml layout junk is most likely there.

![image](https://user-images.githubusercontent.com/15972415/163887381-ad0d514e-9c16-496f-9ee7-6340650c0f28.png)

# 8. Update Colors

`EnvironmentColors.FileTabParentTextBrushKey` tells me to update `FileTabParentText` in the `Environment` category of the theme color

https://github.com/doki-theme/doki-theme-visualstudio/blob/8cee3f04e29d23c1adf51aaa521dfa0b37b6e7cd/buildSrc/assets/templates/DokiDark.vstheme.template#L3084

https://github.com/doki-theme/doki-theme-visualstudio/blob/8cee3f04e29d23c1adf51aaa521dfa0b37b6e7cd/buildSrc/assets/templates/DokiDark.vstheme.template#L5429



