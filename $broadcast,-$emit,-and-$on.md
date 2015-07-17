## $broadcast, $emit, and $on
- $broadcast - 부모 scope에서 자식 scope로 event를 전달한다.
- $emit - 자식 scope에서 부모 scope로 event를 전달한다.
- $on - $broadcast 나 $emit을 통해 전달된 event를 받을 핸들러를 등록한다.

## $broadcast 예제

    $scope.$broadcast('event-request', {
                        from: msg.from,
                        data: msg.data
                    });

## $emit 예제 

    var msg = {
                from: 'request',
                to: 'response',
                data: {
                    message: 'hello'
                }
            };
    $scope.$emit('event-child-update', msg);

## $on 예제 

    $scope.$on('event-response', function (event, msg) {
            console.log('event-response event', event);
            console.log('event-response msg', msg);
            $scope.inputValue = msg.data.message;
        });

## 