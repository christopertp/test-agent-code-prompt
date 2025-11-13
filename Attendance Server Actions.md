'use server';

import { ActionResponse } from '@/lib/utils';
import { revalidatePath } from 'next/cache';

// --- MOCK RBAC & PRISMA SETUP ---
type Role = 'Admin' | 'PK';
const MOCK_USER_ROLE: Role = 'PK'; 
const MOCK_CELL_GROUP_ID = 'group-1'; 

// Mock Data Store
let mockSchedules: { id: string, cellGroupId: string, scheduleDate: Date }[] = [];
let mockAttendances: { id: string, scheduleId: string, personId: string, isPresent: boolean }[] = [];
let mockMembers: { id: string, personId: string, cellGroupId: string, isRemoved: boolean }[] = [
    { id: 'member-1', personId: 'person-1', cellGroupId: 'group-1', isRemoved: false }, 
    { id: 'member-2', personId: 'person-2', cellGroupId: 'group-1', isRemoved: false },
    { id: 'member-3', personId: 'person-3', cellGroupId: 'group-2', isRemoved: false }, 
];
let mockPersons: { id: string, fullName: string }[] = [
    { id: 'person-1', fullName: 'Jane Smith PK' },
    { id: 'person-2', fullName: 'Budi Member A' },
    { id: 'person-3', fullName: 'Citra Member B' },
];

// Mock Prisma Client (Simulasi Logic Database)
const prisma = {
    cellGroupSchedule: {
        findUnique: async (args: any) => mockSchedules.find(s => s.cellGroupId === args.where.cellGroupId && new Date(s.scheduleDate).toISOString().split('T')[0] === new Date(args.where.scheduleDate).toISOString().split('T')[0]),
        create: async (args: any) => {
            const newSchedule = { id: `schedule-${mockSchedules.length + 1}`, ...args.data };
            mockSchedules.push(newSchedule);
            return newSchedule;
        },
    },
    cellGroupAttendance: {
        createMany: async (args: any) => {
            args.data.forEach((d: any) => mockAttendances.push({ id: crypto.randomUUID(), ...d }));
            return { count: args.data.length };
        }
    },
    cellGroupMember: {
        findMany: async (args: any) => mockMembers
            .filter(m => m.cellGroupId === args.where.cellGroupId && m.isRemoved === false)
            .map(m => ({ ...m, person: mockPersons.find(p => p.id === m.personId) }))
    },
    $transaction: async (cb: (prisma: any) => Promise<any>) => cb(prisma)
};
// ----------------------------------------------------------------------


// Server Action untuk menyimpan absensi massal
export async function saveAttendanceAction(formData: FormData): Promise<ActionResponse> {
    const attendanceDateStr = formData.get('attendanceDate') as string;
    const groupMembers: { personId: string, isPresent: boolean }[] = [];

    if (MOCK_USER_ROLE !== 'PK') {
        return { error: 'Akses Ditolak. Hanya PK yang dapat mengambil absensi.' };
    }

    if (!attendanceDateStr || !MOCK_CELL_GROUP_ID) {
        return { error: 'Tanggal dan Group ID wajib ada.' };
    }
    
    // Ambil semua field yang diawali 'member-'
    for (let [key, value] of formData.entries()) {
        if (key.startsWith('member-')) {
            const personId = key.split('-')[1];
            groupMembers.push({
                personId,
                isPresent: value === 'present',
            });
        }
    }

    if (groupMembers.length === 0) {
        return { error: 'Tidak ada anggota untuk diabsen.' };
    }
    
    const attendanceDate = new Date(attendanceDateStr);
    
    try {
        await prisma.$transaction(async (tx) => {
            // 1. Buat atau cari CellGroupSchedule
            let schedule = await tx.cellGroupSchedule.findUnique({
                where: {
                    cellGroupId: MOCK_CELL_GROUP_ID,
                    scheduleDate: attendanceDate, // Prisma can handle date comparison
                },
            });

            if (!schedule) {
                schedule = await tx.cellGroupSchedule.create({
                    data: {
                        cellGroupId: MOCK_CELL_GROUP_ID,
                        scheduleDate: attendanceDate,
                    },
                });
            }
            
            // 2. Siapkan data CellGroupAttendance
            const attendanceData = groupMembers.map(member => ({
                scheduleId: schedule.id,
                personId: member.personId,
                isPresent: member.isPresent,
            }));

            // 3. Simpan data massal (Asumsi: overwrite jika sudah ada, atau menggunakan upsert)
            // Karena ini mock, kita gunakan createMany
            await tx.cellGroupAttendance.createMany({
                data: attendanceData,
                // skipDuplicates: true // Prisma/MySQL logic here
            });
        });

        revalidatePath('/attendance');
        revalidatePath('/reports');
        return { success: `Absensi untuk ${attendanceDateStr} berhasil disimpan.` };

    } catch (error) {
        console.error('Error saving attendance:', error);
        return { error: 'Gagal menyimpan absensi. Coba lagi.' };
    }
}

// Server Side Fetch untuk Halaman Absensi
export async function fetchGroupMembersForAttendance() {
    if (MOCK_USER_ROLE !== 'PK') {
        return { members: [], error: 'Anda tidak memiliki hak untuk mengambil absensi.' };
    }
    
    try {
        // Ambil semua anggota aktif dari Komsel PK
        const members = await prisma.cellGroupMember.findMany({
            where: {
                cellGroupId: MOCK_CELL_GROUP_ID,
                isRemoved: false,
            },
            // include: { person: true }
        });
        
        // Asumsi nama Komsel sudah diketahui dari MOCK_CELL_GROUP_ID
        const groupName = mockGroups.find(g => g.id === MOCK_CELL_GROUP_ID)?.name || 'Komsel Anda';

        return { members, groupName, error: undefined };
    } catch (error) {
        console.error('Error fetching members for attendance:', error);
        return { members: [], error: 'Gagal mengambil daftar anggota.' };
    }
}
