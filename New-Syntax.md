```surface Z color (1 0 0.5) endsurface        # Zinnober
surface R color (1 0 0) endsurface          # Red
surface O color (0.9 0.6 0) endsurface      # Orange
surface Y color (1 1 0) endsurface          # Yellow
surface L color (0.6 0.8 0) endsurface      # Lime
surface G color (0 0.9 0) endsurface        # Green
surface A color (0 0.9 0.7) endsurface      # Aqua
surface C color (0 1 1) endsurface          # Cyan
surface U color (0 0.5 1) endsurface        # Uniform
surface B color (0 0 1) endsurface          # Blue
surface P color (0.5 0 1) endsurface        # Purple
surface M color (1 0 1) endsurface          # Magenta
surface W color (1 1 1) endsurface          # White
surface K color (0 0 0) endsurface          # darK
surface S color (0.8 0.8 0.8) endsurface    # Snow(dirty)

bank p
  set scl -0.5770000 -10.0 10.0 0.1
  set n 12.0000002 3.0 32.0 1.0
  set ro 2.2520000 0.5 10.0 0.1
  set ratio -0.4850000 -10.0 10.0 0.1
  set h 1.0000000 0.5 10.0 0.1
endbank

(point p0 position=[$p.scl 0 0])
(point p1 position=[1 0 0])
(point p2 position=[1 1 0])
(point p3 position=[2 1 1])

(face f0 point_list=[p0 p1 p2])
(face f1 point_list=[p2 p1 p3])

(object obj primitives=[f0 f1])

(mesh meh
	(face f1 point_list=[p2 p1 p3])
)

(tunnel tun0 subdiv=$p.n radius=$p.ro ratio=$p.ratio height=$p.h)

funnel fun0 ({expr $p.n} {expr $p.ro} {expr $p.ratio} {expr $p.h}) endfunnel

circle cir0 ({expr $p.n * 2} 2) endcircle

(group g0
	instance i0 obj scale(2 2 2) translate(3 0 0) endinstance
	instance i1 meh endinstance
	instance i3 cir0 endinstance
)

instance far tun0 endinstance
instance boo fun0 translate(0 5 0) endinstance
instance foo g0 endinstance
instance bar g0 translate(0 -5 0) endinstance

point q0 (3 3 2) endpoint
point q1 (-3 3 2) endpoint
point q2 (-3 -3 2) endpoint
point q3 (3 -3 2) endpoint
mesh claw
	face f0 (.far.v1_0 .far.v1_1 q0) endface
	face f1 (.far.v1_2 .far.v1_3 q1) endface
	face f2 (.far.v1_4 .far.v1_5 q2) endface
	face f3 (.far.v1_6 .far.v1_7 q3) endface
endmesh

instance iclaw claw endinstance

delete
	face .far.f1_1 endface
enddelete
mesh asdf
    face f0 ( .iclaw.q2 .bar.i3.v9 .bar.i3.v7) endface
endmesh
instance i_asdf  asdf endinstance
```