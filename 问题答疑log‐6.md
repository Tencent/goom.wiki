### Q:
go version go1.17.7 darwin/arm64

没有日志，就卡在这里了，好像在几个地方跳来跳去

![image](https://github.com/user-attachments/assets/7656376f-b1f1-48f2-97b2-26bb3abea634)


### A:
这个代码放到里面试试, 跨多线程可能会有一些问题
![image](https://github.com/user-attachments/assets/8ebe5628-22ea-47b8-acef-75d12f1f9ccd)
总结: 一般mock是放到循环里面的每个case中， 比如放到case.prepare()里面， 和case执行， 断言放到一起

参考: 
```
package redismock_test

import (
	"fmt"
	"testing"

	redis_mock "git.code.oa.com/goom/mocker_examples/redis"

	"git.code.oa.com/goom/mocker"
	"github.com/go-redis/redis"
	"github.com/stretchr/testify/suite"
)

// TestUnitReplayWriter 执行入口
func TestUnitRedisRead(t *testing.T) {
	suite.Run(t, new(RedisMockerSuite))
}

// ReplayWriterSuite 测试集
type RedisMockerSuite struct {
	suite.Suite

	mocker  *mocker.Builder
	fakeErr error
}

// SetupTest 初始化
func (s *RedisMockerSuite) SetupTest() {
	// patches初始化
	s.mocker = mocker.Create()
	s.fakeErr = fmt.Errorf("fake error")
}

// TestRedisRead 测试Redis读取Mock
func (s *RedisMockerSuite) TestRedisReadMock() {
	testCases := s.redisRead()

	for _, tc := range testCases {
		s.Run(tc.name, func() {
			// 单测准备
			tc.prepare()
			// 执行
			result := tc.eval(tc)
			// 断言
			s.Equal(tc.wantResult, result)
			// 重置
			s.mocker.Reset()
		})
	}
}

func (s *RedisMockerSuite) redisRead() []Case {
	return []Case{
		{
			name: "success",
			prepare: func() {
				s.mocker.Pkg("github.com/go-redis/redis").ExportStruct("*cmdable").Method("HMGet").
					Apply(func(*cmdable, string) *redis.SliceCmd {
						return &redis.SliceCmd{}
					})
				s.mocker.Pkg("github.com/go-redis/redis").Struct(&redis.SliceCmd{}).Method("Result").
					Return([]interface{}{"value"}, nil)
			},
			params: "key",
			eval: func(tc Case) []interface{} {
				return redis_mock.GetResultFromRedis(tc.params)
			},
			wantResult: []interface{}{"value"},
		},
	}
}

type Case struct {
	name       string
	prepare    func()
	params     string
	eval       func(tt Case) []interface{}
	wantResult interface{}
}

// nolint
type cmdable struct {
	process func(cmd redis.Cmder) error
}

// TestUnitEmpty 空测试
func TestUnitEmpty(t *testing.T) {
}
```