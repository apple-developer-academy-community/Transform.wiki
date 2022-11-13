# Drag & Drop
Xcode 11.4 에서 Swift UI와 함께 등장한 기능이다.
패드 기준 두 앱간 데이터를 주고받거나 앱 내에서 데이터를 옮길 수 있다.

<img src="https://i.stack.imgur.com/vyP0u.gif" width="100">

위와 같이 Long Press를 하면 원하는 형태로 나오도록 하는 것은 ios 14 까지 지원하지 않았다. 따라서 LongPressGesture & DragGesture 를 활용해 직접 구현했다. 하지만 ios 15 부터 [onDrag(_:preview:)](https://developer.apple.com/documentation/swiftui/view/ondrag(_:preview:)) 라는 것이 등장하게 되어 얘기가 달라지게 된다. preview 에 원하는 view 를 넣으면 그것이 미리보기가 되며 덕분에 편하게 커스텀이 가능해졌다.

# onDrag
1. 
```
struct DragAndDropExample: View {
    @State private var text = "DragTest"
    var body: some View {
        VStack {
            Text(text)
                .font(.largeTitle)
                .onDrag({
                    NSItemProvider(object: self.text as NSString)
                })
        }
        
    }
}
```
onDrag 덕분에 텍스트를 꾹 누르면 끌 수 있게 되었습니다.

이제 놓을 수 있는 곳을 추가해봅시다.

# OnDrop(of:delegate:)
onDrop은 정의된 delegate가 제어하는 행동을 사용해 끌어서 놓는 작업을 정의합니다.

이것은 drag 작업에 대한 놓을 수 있는 대상을 제공하는 View 를 반환합니다.

### ondrop 의 세 가지 매개변수
- supportedConentType - Uniform Type Identifier(UTI)

  타입이 있는 엔티티 클래스를 식별하는 문자열입니다. 
- delegate (보낼 곳, 받을 곳)

  DropDelegate 프로토콜을 따르는 타입입니다. 이 대리자는 드롭 동작을 완전히 제어합니다.

```
struct DragDropTarget: DropDelegate { 
    @Binding var text: String 
    @Binding var dropTargetText: String 
    
    func performDrop(info: DropInfo) -> Bool { 
        text = "" 
        dropTargetText = "DragTest" 
        return true 
    } 
} 
```
위의 예시를 업데이트 합니다.
```
struct DragAndDropExample: View {
    @State private var text = "DragTest"
    @State private var dropTargetText = ""
    var body: some View {
        VStack {
            Text(text)
                .font(.largeTitle)
                .onDrag({
                    NSItemProvider(object: self.text as NSString)
                })

            RoundedRectangle(cornerRadius: 20) 
                .fill(.orange) 
                .frame(width: 200, height: 100) 
                .overlay(Text(dropTargetText)) 
                .onDrop(of: [text], delegate: DragDropTarget(text: $text, dropTargetText: $dropTargetText))
        }
    }
}
```
이렇게 되면 RoundedRectangle 이 추가되고 그곳에 텍스트를 드래그 한 뒤에 놓으면 추가됩니다.


또한 .onDrag를 다음과 같이 붙이면 원하는대로 preview를 바꿀 수 있습니다.
```
.onDrag({ 
    NSItemProvider(object: self.text as NSString)
  }) {
      Text("미리보기 입니다.")
  }
```


# 참고
- https://swiftwithmajid.com/2020/04/01/drag-and-drop-in-swiftui/
- https://medium.com/devtechie/drag-drop-in-swiftui-360daa67925

