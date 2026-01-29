# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# 构建项目
xcodebuild -project ../test.xcodeproj -scheme test -configuration Debug build

# 构建并运行到模拟器
xcodebuild -project ../test.xcodeproj -scheme test -destination 'platform=iOS Simulator,name=iPhone 16' build

# 清理构建
xcodebuild -project ../test.xcodeproj -scheme test clean
```

## Architecture

这是一个标准的 SwiftUI iOS 应用：

- **testApp.swift** - 应用入口点，使用 `@main` 标记，定义 `WindowGroup` 场景
- **ContentView.swift** - 主视图组件

## Platform Support

项目支持多平台部署：
- iOS (iPhone/iPad)
- macOS
- visionOS

## Tech Stack

- Swift 5.0
- SwiftUI
- 最低部署目标：iOS/macOS/visionOS 26.2
